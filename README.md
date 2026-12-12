# 🏫 한양대학교 ERICA 캠퍼스 투어 (oss-08-campus-tour)

한양대학교 ERICA 캠퍼스를 처음 찾는 신입생과 방문객이 **방문 전에 온라인으로 캠퍼스를 미리 둘러볼 수 있도록** 만든 웹사이트입니다.
추천 투어 코스를 따라 **주요 건물 · 교내 편의시설 · 주변 맛집**을 순서대로 안내합니다.
HTML · CSS로 제작하고, GitHub(이슈 · 브랜치 · Pull Request · 리뷰)로 협업했습니다.

- 🌐 **배포 사이트:** https://good-10-hello.github.io/oss-08-campus-tour/
- 🗂 **진행 현황:** [Issues](https://github.com/good-10-hello/oss-08-campus-tour/issues?q=is%3Aissue) · [Pull Requests](https://github.com/good-10-hello/oss-08-campus-tour/pulls?q=is%3Apr) · [Milestones](https://github.com/good-10-hello/oss-08-campus-tour/milestones?state=closed) · [기여 그래프](https://github.com/good-10-hello/oss-08-campus-tour/graphs/contributors)
- 📝 **회의록 · AI 활용 내역:** [docs/ai-meeting-log.md](docs/ai-meeting-log.md)

## 👥 팀원 및 역할

| 이름(학번) | GitHub | 담당 페이지 | 역할 |
|---|---|---|---|
| 장재희 (2026025641) | @good-10-hello | 메인 `index.html`, 추천 코스 `pages/course.html` | 팀장: 역할 분담·일정 관리, 이슈·마일스톤·보드 관리, 브랜치 보호 설정, PR 리뷰·병합, 배포 |
| 탁은서 (2026052188) | @eunseotak | 주변 맛집 `pages/food.html` | 디자인: 공통 `css/style.css`(색·글꼴·레이아웃), 디자인 일관성 |
| 최효정 (2026046535) | @ericahyojung | 주요 건물 `pages/buildings.html` + 상세 페이지 4개 | 문서: README, 회의록, 이미지 출처·AI 활용 내역 정리 |
| 박수진 (2026053927) | @soooojinnnn | 교내 편의시설 `pages/facilities.html` | 품질: 링크·이미지 점검, PC·태블릿·휴대폰 테스트 |

## 📁 폴더 구조

```
oss-08-campus-tour/
├── index.html              ← 메인 (장재희)
├── pages/
│   ├── course.html         ← 추천 투어 코스 (장재희)
│   ├── buildings.html      ← 주요 건물 (최효정)
│   ├── library.html        ← 학술정보관 상세 (최효정)
│   ├── engineering.html    ← 제1공학관 상세 (최효정)
│   ├── stadium.html        ← 대운동장 상세 (최효정)
│   ├── lake.html           ← 호수공원 상세 (최효정)
│   ├── facilities.html     ← 교내 편의시설 (박수진)
│   └── food.html           ← 주변 맛집 (탁은서)
├── css/
│   └── style.css           ← 공통 스타일 (탁은서)
├── images/                 ← 직접 촬영 사진 등
├── docs/
│   └── ai-meeting-log.md   ← 회의록 · AI 활용 내역
├── .github/
│   └── pull_request_template.md
├── LICENSE
└── README.md
```

## 🛠 사용 기술 · 페이지 구성

- **사용 기술:** HTML5 (시맨틱 태그), CSS3 (CSS 변수, Flexbox, @media 반응형, :target)
- **배포:** GitHub Pages (main 브랜치에 병합되면 자동 반영)
- **협업 도구:** GitHub Issues · Labels · Milestones · Projects 보드 · Branch · Pull Request · Review

| 페이지 | 파일 | 내용 |
|---|---|---|
| 메인 | `index.html` | 표지 배너, "투어 시작하기" 버튼, 페이지 바로가기 카드 |
| 추천 코스 | `pages/course.html` | 코스 3종 선택 시 코스별 동선 표시, 장소별 팁, 코스 비교 표 |
| 주요 건물 | `pages/buildings.html` | 건물·명소 4곳 소개, 사진 클릭 시 상세 페이지 |
| 교내 편의시설 | `pages/facilities.html` | 식당·카페·편의점 소개, 위치·운영시간 표 |
| 주변 맛집 | `pages/food.html` | 음식 종류별 필터, 맛집 15곳 정보 |

모든 페이지는 공통 header · nav · footer와 **이전 / 다음 버튼**으로 연결되어 있어 순서대로 둘러볼 수 있습니다.

### 실행 방법

- 배포 사이트에 접속하거나, 저장소를 내려받아 `index.html`을 브라우저로 열면 됩니다.
  
## 🤝 협업 규칙

1. **할 일은 이슈로** 등록하고 담당자(Assignee) · 라벨 · 마일스톤을 지정합니다.
2. **main에 직접 커밋하지 않습니다.** (브랜치 보호: PR + 팀원 승인 1명 필수)
3. 작업마다 새 브랜치를 만듭니다. 예: `feat/course-page`, `fix/paths-page-nav`
4. **커밋 메시지:** `종류: 무엇을 했는지 (#이슈번호)` — `feat` 새 기능 · `fix` 오류 수정 · `style` CSS · `docs` 문서
5. **PR**은 템플릿(한 일 · 확인한 것 · 스크린샷 · `Closes #번호`)에 맞춰 작성하고 리뷰어를 지정합니다.
6. **리뷰**는 근거 있는 코멘트를 남기고 Approve 또는 Request changes 합니다.
7. 승인 후 병합하고, 작업 기록을 남기기 위해 브랜치는 삭제하지 않습니다.
8. 파일 · 이미지 이름은 영문 소문자 · 숫자 · 하이픈(-)만 사용합니다.

## 🗓 마일스톤

| 마일스톤 | 내용 | 산출물 |
|---|---|---|
| 1. 프로젝트 기획 및 설계 | 저장소 · 이슈 · 역할 분담 | 공통 뼈대 index.html, README 초안 |
| 2. 웹페이지 제작 | 1인 1페이지 HTML + 공통 CSS | 페이지별 HTML, style.css |
| 3. 최종 점검 및 제출 | 기기별 점검 · 배포 · 문서 | 배포 사이트, 완성 README, v1.0 릴리스 |

## 🔄 GitHub 협업 회고

### 진행 기록

| 날짜 | 내용 |
|---|---|
| 11/14~15 | 저장소 생성, 팀원 계정 공유·초대 |
| 11/19 | 역할 분담, 페이지 구성 확정 |
| 11/23 | 마일스톤 3개·이슈 등록, 공통 HTML 구조 병합 |
| 11/26 | 이슈 담당자 지정, main 브랜치 보호, 협업 규칙 정리 |
| 11/30 | README 병합, 진행 보드 생성, 추천 코스 병합 |
| 12/1 | 메인 페이지·PR 템플릿·라이선스 병합, GitHub Pages 배포 |
| 12/3 | 공통 CSS·맛집 페이지 병합, 경로 오류 발견 |
| 12/5 | 경로 수정, 편의시설 페이지 병합, 전체 기기 점검 |
| 12/6~8 | 표 디자인·건물 사진 병합, 맛집 사진 수정, 메뉴 통일, 코스 고르기 기능 |

### 문제와 해결

| 문제 | 해결 |
|---|---|
| 공통 CSS가 css 폴더 밖에 있어 디자인이 적용되지 않음 | `css/style.css`로 이동, 전체 페이지 경로 통일 |
| 맛집 페이지 위치·메뉴 링크가 달라 404 발생 | `pages/food.html`로 이동, 메뉴 링크 통일 |
| 일부 페이지만 메뉴 구조가 달라 모양이 깨짐 | 공통 header · nav 구조로 통일 |
| 맛집 사진이 다른 가게 카드에 들어감 | 리뷰에서 Request changes로 수정 요청 후 재병합 |
| 기기 점검에서 표 간격이 좁다는 의견 | 공통 CSS에 표 스타일 추가 |

### 배운 점

- 리뷰와 기기별 점검 덕분에 혼자서는 놓쳤을 오류를 병합 전에 찾을 수 있었습니다.
- 파일 위치, 메뉴 구조처럼 함께 쓰는 규칙은 처음에 정해 두어야 나중에 고칠 일이 줄어듭니다.
- 작업을 이슈와 PR 단위로 작게 나누니 서로 덮어쓰지 않고 진행 상황이 잘 보였습니다.

## 🖼 이미지 출처

| 파일 | 내용 | 출처 |
|---|---|---|
| images/library.jpg | 학술정보관 | 직접 촬영 (최효정) |
| images/engineering.jpg | 제1공학관 | 직접 촬영 (최효정) |
| images/stadium.jpg | 대운동장 | 직접 촬영 (최효정) |
| images/lake.jpg | 호수공원 | 직접 촬영 (최효정) |
| images/cafeteria.jpg | 학생식당 입구 | 직접 촬영 (박수진) |
| images/starbucks.jpg | 스타벅스 외부 | 직접 촬영 (박수진) |
| images/ogada.jpg | 오가다 매장 | 직접 촬영 (박수진) |
| images/bluepot.jpg | 블루포트 매장 | 직접 촬영 (박수진) |
| images/chinese1.png | 보배반점 안산한양대점 | 업체 제공 |

## 📜 라이선스

이 프로젝트의 코드는 [MIT License](LICENSE)로 공개합니다. 누구나 출처를 밝히면 자유롭게 사용·수정할 수 있습니다.
단, 직접 촬영한 사진의 저작권은 촬영자에게 있습니다.



### 주변 맛집 이미지 출처

| 이미지 파일명 | 식당명 | 출처 |
|---|---|---|
| korean1.png.png | 동양솥밥 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| korean2.png.png | 교반 육회비빔밥 안산상록수점 | 네이버 플레이스 업체 등록 사진 |
| korean3.png.png | 밀숲 안산한양대점 | 네이버 플레이스 업체 등록 사진 |
| chinese1.png | 보배반점 안산한양대점 | 네이버 플레이스 업체 등록 사진 |
| chinese2.png.png | 탕화쿵푸마라탕 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| japanese1.png.png | 담결 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| japanese2.png.png | 백소정 안산한양대점 | 네이버 플레이스 업체 등록 사진 |
| japanese3.png.png | 면식당 안산한양대점 | 네이버 플레이스 업체 등록 사진 |
| western1.png.png | 쓰리파스타 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| western2.png.png | 파앤피파스타하우스 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| western3.png.png | 투파인드피터 한양대에리카점 | 네이버 플레이스 업체 등록 사진 |
| asian1.png | 남월 쌀국수 안산한양대 본점 | 네이버 플레이스 업체 등록 사진 |
| asian2.png.png | 인더비엣 | 네이버 플레이스 업체 등록 사진 |
| asian3.png.png | 자이카 | 네이버 플레이스 업체 등록 사진 |

맛집 사진은 각 업체가 네이버 플레이스에 등록한 사진을 참고하였습니다. 이미지의 저작권은 각 권리자에게 있으며, 프로젝트의 MIT 라이선스는 해당 외부 이미지에 적용되지 않습니다.

## 🤖 AI 활용 내역

- 활용 도구: ChatGPT (최효정, 박수진, 탁은서), Claude (장재희)
- 활용 목적: HTML 코드 작성 보조, 오류 해결 및 GitHub 사용법 참고
- AI의 답변을 참고하여 프로젝트에 맞게 코드를 수정하고 검토함.
