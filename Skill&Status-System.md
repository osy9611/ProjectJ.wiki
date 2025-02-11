# Skill&Status System

<aside>

Project J 에서는 캐릭터의 스킬 및 능력치 관리 시스템을 구축했다.

이 시스템은 스킬 실행, 쿨타임 관리, 능력치 적용, 버프 시스템을 포함하고 있으며,
ActionManager & StatusAgent를 활용하여 보다 효율적인 게임 플레이를 지원한다.

</aside>

### 주요 기능

| 시스템 | 기능 |
| --- | --- |
| **Skill 시스템** | `ActionManager`를 이용한 **스킬 등록/실행** |
|  | `BaseAction`을 활용한 **쿨타임 & 판정 시스템** |
|  | `SkillAgent`를 활용한 **자동 스킬 실행 & 버프/이펙트 연계** |
| **Status 시스템** | `StatusAgent` 기반 **능력치 및 HP 관리** |
|  | `BuffManager`를 활용한 **버프 등록 및 해제** |
|  | `CalcTotalStatus()` 기반 **공격력/방어력 계산 및 HP 감소 처리** |

### Skill 시스템 개요

- ActionManager 기반 스킬 등록 및 실행
    - 캐릭터(플레이어/몬스터) 타입별 스킬 등록
    - 자동 전투 및 AI 스킬 실행 지원
    - 스킬 등록 코드
        
        ```csharp
        public void RegisterSkill(int skillId)
        {
            if (!actions.ContainsKey(skillId) || nowSkillId == skillId)
                return;
        
            if (actions[skillId].IsCool)
                return;
        
            nowSkillId = skillId;
            actor.EventEmmiter.AddListener(actions[nowSkillId].Execute);
            RegisterCoolTime(nowSkillId);
        }
        
        ```
        
    - 스킬 자동 실행 코드
        
        ```csharp
        public void RegisterSkillAuto()
        {
            if (actions == null || actions.Count == 0)
                return;
        
            foreach(var action in actions.Values)
            {
                if (action.IsCool)
                    continue;
        
                RegisterSkill(action.SkillInfo.skill_Id);
                break;
            }
        }
        
        ```
        
- BaseAction을 활용한 스킬 판정 및 실행
    - 스킬 실행 시 OnJudge()를 호출하여 대상 판정 수행
    - 공격 타입(근접/원거리)에 따라 피해 적용
    - 스킬 판정 코드
    
    ```csharp
    public virtual void OnJudge()
    {
        checkActors.Clear();
        Args<float, float, float> args = new Args<float, float, float>(
            skillInfo.skill_range, skillInfo.skill_radius, skillInfo.skill_scale);
        checkActors = Managers.Judge.CheckHit(actionManager.Actor, 
            (DesignEnum.SkillAttackType)skillInfo.skill_attackType, args);
    
        foreach (var checkActor in checkActors)
        {
            if (checkActor.FSM.CheckPrevState(Define.ObjectState.Death))
                continue;
    
            OnHitSound();
            checkActor.StatusAgent.CalcDecreaseHP(StatusDefine.HPType.NowHP, actionManager.Actor);
        }
    }
    
    ```
    

### Status 시스템 개요

- StatusAgent 기반 캐릭터 능력치 관리
    - 공격력, 방어력, HP를 그룹별로 관리
    - 모든 능력치를 합산하여 최종 상태를 계산
    - 능력치 계산 코드
        
        ```csharp
        public void CalcTotalStatus()
        {
            totalStatus[(int)DesignEnum.AttributeId.Atk] = 0;
            totalStatus[(int)DesignEnum.AttributeId.Def] = 0;
        
            foreach (var groupStatus in status)
            {
                totalStatus[(int)DesignEnum.AttributeId.Atk] += groupStatus[(int)DesignEnum.AttributeId.Atk];
                totalStatus[(int)DesignEnum.AttributeId.Def] += groupStatus[(int)DesignEnum.AttributeId.Def];
            }
        }
        
        ```
        
    - 공격력/방어력에 따른 계산 코드
        
        ```csharp
        public void CalcDecreaseHP(StatusDefine.HPType hpType, BaseActor checkActor)
        {
            CalcTotalStatus();
            long damage = checkActor.StatusAgent.TotalStatus[(int)DesignEnum.AttributeId.Atk] 
                - totalStatus[(int)DesignEnum.AttributeId.Def];
        
            actor.Creature.HudUnitInfo.SetDamage(damage);
            if (damage > 0)
            {
                DecreaseHP(hpType, damage);
            }
        }
        
        ```
        
- BuffManager를 통한 버르 등록 및 해제 시스템
    - 공격력 증가/감소, 출혈 효과 등의 효과 구현
    - 지속 시간, 간격을 계산하여 효과 적용
    - 버프 등록 코드
        
        ```csharp
        public void Register(int buffId)
        {
            BaseBuff buff = null;
            buffInfo info = Managers.Data.BuffInfos.Get(buffId);
        
            switch ((DesignEnum.BuffType)info.buff_type)
            {
                case DesignEnum.BuffType.AddATK:
                    buff = new AddATK();
                    break;
                case DesignEnum.BuffType.LowDEF:
                    buff = new LowDEF();
                    break;
                case DesignEnum.BuffType.Strun:
                    buff = new Strun();
                    break;
            }
        
            if (buff == null)
                return;
        
            buff.Init(this, new Args<BaseActor, buffInfo>(actor, info));
            buffs.Add(buff);
            actor.EventEmmiter.AddListener(buff.Execute);
        }
        
        ```
        
    - 버프 효과 적용 코드 (예 : 공격력 증가)
        
        ```csharp
        protected override void Active()
        {
            actor.StatusAgent.IncreaseStatus(StatusDefine.StatusGroupId.Buff, 
                DesignEnum.AttributeId.Atk, (long)buffInfo.buff_arg1, buffInfo.buff_usePercent);
        }
        
        ```
        
    - 버프 해제 코드
        
        ```csharp
        protected override void DeActive()
        {
            base.DeActive();
            actor.StatusAgent.DecreaseStatus(StatusDefine.StatusGroupId.Buff, 
                DesignEnum.AttributeId.Atk, (long)buffInfo.buff_arg1, buffInfo.buff_usePercent);
        }
        
        ```