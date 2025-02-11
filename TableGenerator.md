# TableGenerator

<aside>

Project J에서는 대량의 게임 데이터를 효율적으로 관리하기 위해, XML 기반 데이터 처리 및 직렬화 시스템을 개발하였다.

이 시스템은 Protobuf-net을 이용한 바이너리 직렬화를 기반으로, 데이터 로드를 진행하였다.

</aside>

### Table Generator의 전체적인 흐름

![image](https://github.com/user-attachments/assets/c3eb4fa4-d909-4ab9-a7b8-ffc8c3fc5bcb)

- 설명
    - XML 데이터를 기반으로 자동으로 C# 클래스를 생성
    - Protobuf-net을 이용해 데이터를 직렬화 & .byte 파일로 저장
    - 게임 실행 시, DataMgr이 .byte 파일을 로드하여 역직렬화
    - Dictionary 기반의 캐싱 시스템을 통해 빠른 데이터 검색 지원

### 시스템 개요

**Design Automation Generator**

- XML 기반으로 SKillInfo, BuffInfo 등의 데이터를 관리
- 자동으로 C# 클래스를 생성하여 코드 수정 없이 활용 가능
- Protobuf-net을 이용한 데이터 직렬화 및 .byte 파일 저장
- 예제 코드(SkillInfo 생성 예제)
    
    ```csharp
    [ProtoContract]
    public class skillInfo
    {
        [ProtoMember(1)] public int skill_Id;
        [ProtoMember(2)] public float skill_coolTime;
        [ProtoMember(3)] public int effect_Id;
        public skill_effectInfo effect_Id_ref; // 참조 연결
    }
    ```
    

**DataMgr**

- Dictionary + ArraySegment<byte> 기반의 데이터 캐싱 시스템을 구현
- XML → .byte 변환된 데이터 파일을 로드하여 역직렬화
- 데이터 로딩 과정
    
    ```csharp
    public void LoadData(TableId dataType, byte[] data)
    {
        loadHandlerList[(int)dataType](data);
    }
    ```
    
- Dictionary + ArraySegment<byte>를 활용한 빠른 검색
    
    ```csharp
    public skillInfo Get(int unit_Class, int unit_type, int skill_Id)
    {
        skillInfo value = null;
        if(datas.TryGetValue(GetIdRule(unit_Class, unit_type, skill_Id), out value))
            return value;
        return null;
    }
    ```
    

 **DataMessageSerializer**

- Protobuf-net을 활용하여 모든 데이터를 .byte 파일로 저장
- Skill. Buff, Quest 등의 데이터를 단일 인터페이스로 관리
- 바이너리 직렬화 & 역 직렬화 코드
    
    ```csharp
    public byte[] Serialize(object tableInfos)
    {
        MemoryStream stream = new MemoryStream();
        Serializer.Serialize(stream, tableInfos);
        return stream.ToArray();
    }
    
    public object Deserialize(int tableId, byte[] buffer)
    {
        MemoryStream stream = new MemoryStream(buffer);
        return tableId switch
        {
            1013 => Serializer.Deserialize<skillInfos>(stream),
            1015 => Serializer.Deserialize<skill_effectInfos>(stream),
            _ => null
        };
    }
    
    ```