# RealSnap Web App — Renewal Prototype (B안)

RealSnap 웹앱 리뉴얼의 **데스크탑 + 모바일 화면 프로토타입**이에요. 화면 44개가 `index.html` 하나에 들어 있고, 클릭해서 화면 사이를 이동할 수 있어요.

## 실행

`index.html` 하나에 폰트, 이미지, 영상, 런타임(React 18.3.1)이 모두 들어 있어서 외부 요청이 없어요.

- 더블클릭으로 바로 열 수 있어요.
- 로컬 서버(`python3 -m http.server 8000`)나 **GitHub Pages**(Settings → Pages → `main` / `root`)로 열어도 돼요.
- 파일 크기는 약 21MB예요. 영상과 이미지가 파일 안에 들어 있어서 그래요.

## 둘러보기

- 왼쪽 하단 **Screens** 버튼을 누르면 전체 화면 목록이 열려요. 이 버튼은 프로토타입 탐색용이라 실제 UI에는 들어가지 않아요.
- 특정 화면으로 바로 가려면 URL 해시를 쓰면 돼요. 예: `index.html#Create`, `index.html#MobileTry`
- 데스크탑 화면은 1440px 기준이에요.
  - 1023px 이하(iPad 세로)에선 사이드바가 아이콘만 남기고 자동으로 접혀요.
  - 홈과 Create 배너는 1360px을 기준으로 와이드 이미지와 중간 폭 이미지가 바뀌어요.
- 모바일 화면(`Mobile…`)은 390px 폭으로 가운데에 표시돼요.

## 화면 목록

### 데스크탑 — 홈

| 해시 | 화면 |
|---|---|
| `#Main` | 홈 (로그인) — 무드 캔버스 배너, 퀵스타트 |
| `#MainNew` | 홈 (첫 로그인) — 5 크레딧 웰컴 배너, 시작 가이드 |
| `#HomeGuest` | 홈 (비로그인) — 무료 크레딧 / 무드 캔버스 롤링 배너, 툴 썸네일 |
| `#SignupGate` | 생성 시 가입 유도 |
| `#MainWebinar` · `#MainWebinarEN` · `#MainWebinarJA` | 홈 (로그인) + 웨비나 — 상단 블랙 띠배너, Quick start 제목 아래 · 썸네일 위 배너가 웨비나 ↔ Mood Canvas 롤링. KO · EN · JA |
| `#HomeWebinar` · `#HomeWebinarEN` · `#HomeWebinarJA` | 홈 (비로그인) + 웨비나 — 상단 블랙 띠배너, 롤링 배너 첫 장 웨비나 (다크). KO · EN · JA |

### 데스크탑 — 만들기

| 해시 | 화면 |
|---|---|
| `#Create` | Create — 롤링 배너, 기능 목록 (Image / Video / Design) |
| `#MoodCanvas` | Mood Canvas — 템플릿, 내 캔버스 |
| `#MoodCanvasEditor` | Mood Canvas 에디터 (노드) |
| `#Lookbook` 외 `#Lookbook…` 13개 | 룩북 — 빈 화면, 생성 중, 결과, 스타일·모델·포즈·카메라 설정, Correct, 버전 비교, 10장 배치 |
| `#EditImage` | Retouch |
| `#FashionFilm` | Fashion Film |
| `#ProductShot` | Product Shot |

### 데스크탑 — 탐색 · 계정

| 해시 | 화면 |
|---|---|
| `#Styles` | Explore — 스타일 |
| `#ExploreCanvases` | Explore — 무드 캔버스 |
| `#Assets` | Assets — 결과물, 캔버스, 업로드, 브랜드 |
| `#Pricing` | Plans & Credits — 요금제, Enterprise 모듈 |
| `#ContactSales` | Contact sales 폼 |
| `#Help` | Tutorials & Help |
| `#AccountMenu` | 계정 메뉴 열림 (크레딧, 친구 초대, 언어) |
| `#CreditLevels` | 크레딧 링 단계별 표시 |

### 모바일

| 해시 | 화면 |
|---|---|
| `#MobileTry` | 홈 (비로그인) — 배너, 툴 선택, Contact sales 버튼 |
| `#MobileHomeSigned` | 홈 (로그인) — 크레딧 칩 |
| `#MobileHomeWebinarSigned` · `…EN` · `…JA` | 홈 (로그인) + 웨비나 — 모바일 띠배너는 로그인 전과 같은 문구 |
| `#MobileHomeWebinar` · `…EN` · `…JA` | 홈 (비로그인) + 웨비나 — 한 줄 띠배너(핑크 "무료" 뱃지), 롤링 배너 첫 장 웨비나, 한 방향 무한 롤링. KO · EN · JA |
| `#MobileMenu` | 햄버거 메뉴 — 친구 초대, Editorial / Updates / Pricing, 언어 |
| `#MobileTool` | 툴 화면 |
| `#MobileSetup` | 스타일 선택 시트 |
| `#MobilePhoto` | 사진 추가 시트 |
| `#MobileLimit` | 생성 시 가입 유도 시트 |
| `#MobileResult` | 결과 (생성 중 → 완료) |
| `#MobileStyle` | 스타일 풀스크린 뷰어 |
| `#MobileNoCredits` | 크레딧 부족 — 요금제 / 친구 초대 |
| `#MobilePricing` | 요금제 |
| `#MobileContact` | Contact sales 폼 |

## 주요 정책 (프로토타입 기준)

- 가입 시 무료 **5 크레딧**
- 친구 초대: 친구가 가입하면 초대한 사람에게 **20 크레딧**
- 크레딧 소모: Lookbook 1.5, Studio Shot 1, Product Shot 1
- 요금제
  - Freelancer: 월 $49 (연간 결제 시 $44)
  - Agency: 월 $298 (연간 결제 시 $268)
  - Enterprise: 별도 문의 → Contact sales 폼으로 연결
- 툴: Lookbook, Studio Shot, Product Shot, Acc Lookbook, Multi Shot, Location, Retouch, Fashion Film, Video Editor, Mood Canvas, Campaign Graphics, Design Studio
  - Video Editor와 Design Studio는 Enterprise 전용이에요.
- 라이트 모드만 있어요. 다크 모드는 뺐어요.

## 디자인 토큰

| 용도 | 값 |
|---|---|
| 브랜드 레드 | `#e8251a` |
| 텍스트 / 프라이머리 버튼 | `#09090b` / `#18181b` |
| 보조 텍스트 | `#71717a` |
| 보더 | `#e4e4e7` |
| 서피스 | `#fafafa` / `#f4f4f5` |
| 폰트 | Pretendard JP Variable (본문), Druk Wide Medium (캠페인 헤드라인) |
| UI 라이브러리 기준 | shadcn/ui |

## 참고

- 디자인 확인용 프로토타입이라 실제 로그인, 결제, 생성 기능은 없고 상태만 흉내 내요.
- 이미지와 영상은 데모용 샘플이에요.
- 웨비나 배너
  - 데스크탑 배경은 너비별 3장(1440 · 1024 · 768 기준)이고, 브라우저 폭이 좁아지면 오른쪽 기준으로 왼쪽이 잘려요.
  - 데탑 띠배너 문구는 로그인 전(실습 크레딧 받고 첫 룩북 완성하기)과 로그인 후(리얼스냅과 함께 첫 AI 룩북 만들기)가 달라요. 모바일은 로그인 전후 같아요(첫 AI 룩북 완성하기).
  - 띠배너 X를 누르면 닫혀요. 문구는 `lang` 값(ko · en · ja)에 따라 바뀌어요.
- Pretendard JP는 SIL Open Font License 1.1을 따라요.

## 요금 (2026.12.08)
- Basic 월 $19 · 연간 결제 시 월 $17, 월 25크레딧. Freelancer · Agency 가격은 그대로예요.
- 가격은 달러 기준이고, 언어별로 그 나라 화폐로 바꿔서 보여줘요(`lang` = ko → 원, 천 원 단위 반올림 · ja → 엔, 100엔 단위 반올림 · 그 외 → 달러). 환율은 1달러 = 1,350원 / 160엔으로 고정해 뒀어요.
- 크레딧 추가 구매: 20 · 50 · 100 · 200 크레딧, $16 · $40 · $80 · $160 (크레딧당 $0.80, 어떤 구독보다 살짝 비싸게).
- 크레딧 기준: 생성할 때마다 차감(Lookbook 1.5 · Studio Shot · Product Shot 1), 평균 이미지 1장당 약 0.5–0.8크레딧. 플랜 카드의 이미지 수도 이 기준(크레딧 × 1.25–1.875)으로 맞췄어요. 데스크탑은 `#BuyCredits` 페이지(플랜 페이지·상단 크레딧 메뉴·크레딧 소진 화면의 Buy credits에서 이동), 모바일은 `#MobilePricing`의 Extra credits 섹션과 크레딧 부족 시트의 Buy credits 버튼에서 들어가요.
- Enterprise는 플랜 카드에서 빼고 아래 Enterprise 섹션 하나로 합쳤어요.

## 모바일 랜딩 B안 · A/B 테스트 (2026.12.10)
- 새 화면: `MobileLandingB`(가치 전달 랜딩), `MobileSignupDoneB`(가입 완료 · PC 링크 보내기), `MobileContinueSheetB`(모바일에서 계속하기 안내), `DesktopEditGuideB`(PC 첫 접속 편집 가이드 3단계)
- A = 기존 모바일 홈(`MobileTry`), B = 위 흐름
- 대상: 모바일로 처음 들어온 비로그인 방문자만 (기존 회원·로그인 상태·PC·태블릿은 전부 A)
- 첫 방문 때 익명 ID 기준 랜덤 50:50, 같은 사람은 계속 같은 안으로 고정. 유입 경로(utm) 같이 기록
- 기간: 최소 2주 노출 + 마지막 가입자 14일 전환까지 (대략 한 달)
- B안도 모바일 생성은 가능, 편집만 PC로 안내. PC 링크 메일은 로그인된 상태로 작업 화면에 바로 진입, 그 첫 접속에만 가이드 노출
- 이벤트: 'PC로 링크 보내기' 클릭, 메일 링크 열림, 가이드 완료/건너뛰기
- 핵심 지표: 모바일 가입 후 14일 내 유료 전환율 / 보조: 7일 내 PC 재방문, 첫 생성물 다운로드·편집률, 무료 크레딧 소진율 / 가드레일: 가입률
- 워크스페이스(룩북 결과 화면): 결과 이미지 영역 높이 `clamp(240px, calc(100vh - 440px), 460px)` — 낮은 화면에서도 Edit 버튼 줄이 프롬프트 창 위에 보임

## 편집 도구 업데이트 개선안 (2026.12.15)

12/14 개발 공유분(착장 · 마스크 편집 자동 아이템 찾기, 요소 편집 추가)에 대한 UX/UI 개선안이에요. 화면 목록의 「편집 도구 업데이트 개선안」 그룹에 있어요.

| 해시 | 화면 |
|---|---|
| `#EditV2Entry` | 착장 편집 ① 처음 열었을 때 — 자동으로 아이템 찾기, 편집 종류는 칩 |
| `#EditV2Swap` | 착장 편집 ② 아이템 교체 |
| `#EditV2Fit` | 착장 편집 ③ 핏 · 기장 (상의) |
| `#EditV2FitShoes` | 착장 편집 ④ 핏 · 기장 (신발) |
| `#EditV2Logo` | 착장 편집 ⑤ 디테일 · 로고 — 로고 넣기 |
| `#EditV2Detail` | 착장 편집 ⑤-2 디테일 바꾸기 — 찾은 디테일이 없을 때 |
| `#EditV2Mask` | 마스크 편집 — 사진에서도 고르기, 「부분」 항목 복구 |
| `#EditV2Layer` | 레이어 편집 (기존 이름: 요소 편집) |
| `#EditV2LayerReplace` | 레이어 편집 ② 다른 아이템으로 바꾸기 |
| `#EditV2MaskSpec` | 마스크 · 선택 영역 표시 규칙 (선 색 · 굵기 · 여러 개 선택 색, 바운딩 박스) |

- 이름: 요소 편집 → **레이어 편집 (Layer Edit)**
- 용어 통일: 옷 → 아이템 (신발 · 가방 포함), 부속 → 디테일, 교체 → 아이템 교체
- 선택 표시: 선택 = 아이템 색 실선 1.75px, 마우스 올림 = 흰 점선 1.5px. 모든 편집 툴 공통
- 알약: 진행 중(로딩)은 사진 가운데, 안내는 사진 아래. 선 위의 값은 흰 바탕 작은 태그
- 비활성 버튼은 이유를 버튼 글자로 보여 줌 (예: 「바꿀 아이템을 골라 주세요」)
- 화면별 세부 규칙은 디자인 캔버스의 각 화면 아래 메모에 있어요
