# **Project J Wiki**

**Project J**는 KoyocoGames의 **Project R.O.A.D** 개발 참여 후 얻은 기술과 경험을 정리하고, 데이터 관리 및 UI 시스템 등을 직접 구현한 프로젝트입니다.
이후 더 효율적이고 확장 가능한 시스템을 목표로 Project T라는 개선 프로젝트로 이어졌습니다.

ProjectT 에서는 기존 프로젝트에서의 개선 포인트를 반영하여 유지모수성과 확장성을 고려한 구조를 설계하고 있습니다.

🔗 [**Project T GitHub 바로가기**](https://github.com/osy9611/ProjectT)

---

## **주요 기술 정리**

| **기능** | **설명** |
| --- | --- |
| [**Table Generator**](https://github.com/osy9611/ProjectJ/wiki/TableGenerator) | XML 기반 데이터 관리 및 자동 코드 생성 |
| [**Resource Manager**](https://github.com/osy9611/ProjectJ/wiki/ResourceManager) | Addressable을 활용한 리소스 로딩 |
| [**Skill & Status System**](https://github.com/osy9611/ProjectJ/wiki/Skill&Status-System) | 스킬 및 스테이터스 시스템 |
| [**UI System**](https://github.com/osy9611/ProjectJ/wiki/UI-System) | UI 계층 구조화 (Scene UI, Popup UI, Element UI) |

---

## **Project J와 Project T 비교**

|  | **Project J** | **Project T (개선 프로젝트)** |
| --- | --- | --- |
| **데이터 처리** | XML 기반 테이블 관리 | **CodeDom 기반 자동화 개선** |
| **리소스 관리** | Addressable 사용 | **UniTask 적용으로 비동기 로딩 최적화** |
| **UI 시스템** | Scene / Popup / Element 구조 | **Static / Dynamic / System 구조 개선** |
| **빌드 자동화** | Jenkins 기반 빌드 | **Firebase Addressable 빌드 시스템 세분화** |
| **씬 관리** | 기본 Addressable 씬 로딩 | **데이터 유지 기능 추가** |

---

## **프로젝트 목표**

1. **Project R.O.A.D 기술 정리 및 문서화**
    - 데이터 관리 방식
    - UI 시스템 구조 및 최적화
2. **기술 경험 확장 및 개선**
    - 기존 코드 유지보수성 향상
    - Addressable 및 리소스 로딩 최적화
3. **Project T와의 연계**
    - Project J에서 부족했던 기술 및 문제점을 개선하여 Project T에서 **확장성과 유지보수성을 고려한 구조**로 재구성

---

## **관련 링크**

- [**Project J GitHub Wiki**](https://github.com/osy9611/ProjectJ/wiki)
- [**Project T GitHub Repository**](https://github.com/osy9611/ProjectT)
- [**Project R.O.A.D 데모 영상**](https://www.youtube.com/watch?v=eXGDh9YU4eA&t=3s)