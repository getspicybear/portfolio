# 신지웅 포트폴리오 유저플로우

## 소개 · 작업 · 연락 상태 확인 (시나리오 1 · 3)

```mermaid
flowchart LR
    entry(["사이트 링크"]) -->|F-7 검색·공유 문구| home["S-01 홈 · F-1"]
    home -->|소개 또는 과정 메뉴| about["S-02 소개와 작업 과정 · F-2"]
    home -->|도구와 관심사| skills["S-04 도구와 관심사 · F-2"]
    about -->|아래로 스크롤| projects["S-03 프로젝트 · F-3"]
    projects -->|아래로 스크롤| skills
    home -->|연락 메뉴| footer["S-05 연락과 둘러보기 · F-5"]
    skills -->|아래로 스크롤| footer
    footer -->|맨 위로| home
    home -->|소리 켜기 또는 끄기| sound["버튼 상태 갱신 · F-6"] --> home
```

## 프로젝트 데모 · 돌아오기 (시나리오 2)

```mermaid
flowchart LR
    home["S-01 홈 · F-1"] -->|프로젝트 보기| projects["S-03 프로젝트 · F-3"]
    projects -->|데모 열기 · F-4| demo["AI 타로카드 외부 데모 · 새 탭"]
    demo -->|기존 탭으로 돌아오기| projects
    projects -->|아리아 기획 과정| about["S-02 작업 과정 · F-2"]
    projects -->|셔틀 핏 분석 방법| skills["S-04 도구와 관심사 · F-2"]
    footer["S-05 푸터 · F-5"] -->|프로젝트 다시 보기| projects
```

- S-01~S-05는 한 페이지 안의 화면 구간이다. (F-1~F-5)
- 사운드는 공통 버튼에서 조절하며 화면 구간을 이동하지 않는다. (F-6)
- 공유 링크는 포트폴리오에 진입하고 데모 링크는 별도 탭을 연다. (F-4 · F-7)

---
