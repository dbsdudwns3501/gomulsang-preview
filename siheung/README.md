# 시흥 고물상 시흥자원 — 오토뉴스 스타일 GEO 홈페이지 (`deliverables/siheung-geo-autonews/`)

2026-12-28: `deliverables/siheung-geo/`의 **검증 완료 데이터**(네이버 플레이스 시흥자원 `place id 2050646954`, 2026-12-28 기준)·**실제 사진 7장**·`llms.txt`·`robots.txt`·`sitemap.xml`을 그대로 승계해, **오토뉴스(autonews.kr) 스타일**(`#F2F2F2` 배경 · `#FFFFFF` · `#1C69D4` 블루 포인트 · 직각 에디토리얼 레이아웃)로 다시 만든 정적 홈페이지 패키지입니다. 기존 `deliverables/siheung-geo/` 원본 폴더는 그대로 보존했습니다.
모든 상호·주소·전화·영업시간·품목·사진은 원본 `deliverables/siheung-geo/`의 2026-12-28 네이버 플레이스 확인값만 사용했으며, 없는 정보·가격·후기·인증은 만들지 않았습니다.

- 톤/컬러: 딥네이비 + 그린 (`#102a43` / `#1d6b52`) → **화이트/그레이 밴드 + `#1C69D4` 블루 포인트**
- 폰트: Pretendard 계열 산세리프, 본문 16px — 외부 CDN·웹폰트 없음 (CSS 인라인)
- 모서리: 전역 `border-radius: 0`, 1px 헤어라인만 사용 (그림자·그라데이션 없음)

---

## 1. 패키지 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 메인 페이지 (한국어, 모바일 360px 우선 + 데스크톱 1280px 반응형, CSS 인라인) |
| `robots.txt` | 원본에서 그대로 승계 — AI 크롤러 전면 허용 (GPTBot·OAI-SearchBot·ChatGPT-User·ClaudeBot·PerplexityBot·Google-Extended·Yeti 등) |
| `llms.txt` | 원본에서 그대로 승계 — AI 검색엔진용 시흥자원 핵심 요약 (상호·주소·전화·영업시간·품목·FAQ·출처) |
| `sitemap.xml` | 원본에서 그대로 승계 — 사이트맵 (2026-12-28 기준) |
| `geo-check.json` / `render-check.json` | GEO v2 채점 · Playwright 렌더 검증 원본 결과 (2026-12-28, 오토뉴스 버전 재측정) |
| `assets/logo.svg` · `assets/favicon.svg` | 심볼 로고(시흥자원: 육각 순환 + 다이아몬드 코어, 블루 `#1C69D4`) = 파비콘(같은 SVG). 헤더 좌측 34px(모바일 28px) + 탭 아이콘 |
| `assets/img/*.jpg` | 네이버 플레이스 업체 등록 사진 27장 중 7장(히어로 1장 + 갤러리 6장) + OG 커버 1장 (압축본) |
| `preview-mobile.png` / `preview-desktop.png` | Playwright 렌더 확인 스크린샷 (360×800 / 1280×900) |
| `preview-mobile-full.png` / `preview-desktop-full.png` | 같은 렌더의 전체 페이지 스크린샷 (하단 고정바 숨김) |

---

## 2. 네이버 플레이스에서 추출한 실제 정보 (2026-12-28)

| 항목 | 확인 값 | 출처 |
|---|---|---|
| 상호 | **시흥자원** | 플레이스 홈·정보 |
| 카테고리 | **고물상** | 플레이스 홈·정보 |
| 지번 주소 | **경기 시흥시 정왕동 1507-7** | 플레이스 홈·지도 탭 「주소」 |
| 도로명 주소 | **없음** — 플레이스에 도로명 주소가 등록되어 있지 않음 (`roadAddress: null`) | 플레이스 데이터·지도 탭 |
| 전화번호 | **010-3198-7019** — 플레이스 홈 「전화번호 보기」 클릭 후 표시. 간판 사진에도 같은 번호가 보임 | 플레이스 홈 (`hasMobilePhoneNumber: true`) |
| 영업시간 | **월~토 06:30 ~ 18:30** (하루 12시간, 주 6일) | 플레이스 영업시간 펼침 |
| 휴무일 | **매주 일요일 정기휴무** | 플레이스 영업시간 펼침 |
| 주차 | **주차 가능** | 플레이스 정보 탭 「편의시설 및 서비스」 |
| 반려동물 | **반려동물 동반 가능** | 플레이스 정보 탭 |
| 출입구 | **출입구 휠체어 이용가능** | 플레이스 정보 탭·상단 배지 |
| 좌표 | 위도 `37.3450271`, 경도 `126.755898` | 플레이스 지도 데이터 |
| 대표 키워드 | **고물상, 시흥고물상, 고철, 비철, 폐전선** | 플레이스 정보 탭 |
| 업체 소개(원문 요지) | “안녕하세요. 시흥 지역 고철 및 비철금속 매입 전문 업체 시흥고물상 시흥자원입니다. … 고철(일반고철, 중량고철, 철스크랩), 비철(구리, 동, 알루미늄, 신주, 스테인리스), 폐전선(각종 전선 및 전기 케이블), 공장 고철, 건설현장 고철, 재활용 자원 매입 … 정왕동, 배곧동, 은행동, 대야동, 신천동, 장곡동, 능곡동, 목감동, 월곶동, 군자동 등 시흥시 전 지역 문의 환영” | 플레이스 정보 탭 「소개」 (업주 작성) |
| 가까운 버스 정류장 | 군서초등학교(도보 4분, 약 258m, 1·30·5602), 삼육주유소(도보 6분, 약 380m), 경기스마트고등학교(도보 7분, 약 412m, 1·30·5602), 시화중학교(도보 10분, 약 590m, 23·62), 경기스마트고사거리(도보 11분, 약 640m) | 플레이스 지도 탭 주변 정류장 데이터 |
| 사진·리뷰 | **업체 사진 27장**(2026-10~11 업로드, `mediaSource: business`), **리뷰 탭 없음·등록 리뷰 0건** (`fsasReviews.total: 0`, visitorReviewsTotal 없음) | 플레이스 사진 탭·홈 상단 |
| 클립 | 없음 (`clipTotal: 0`) | 플레이스 데이터 |
| 톡톡·챗봇·예약·홈페이지 | 없음 (`talktalkUrl: null`, `chatBotUrl: null`, `naverBooking` 비어 있음, `homepages` 없음) | 플레이스 데이터 |

### 확인되지 않아 **기재하지 않은** 내용
- 매입 단가·가격표, 정산 시점·방식, 방문 견적 비용, 최소 수거량 → 플레이스에 공개된 바 없음. FAQ에는 “고정 단가가 공개되어 있지 않으니 전화 상담 후 안내”라고만 적었습니다.
- **출장 방문수거 여부** → 시흥자원 소개 문구에는 방문수거 언급이 없어 “방문수거” 문구를 일절 넣지 않았습니다. (조이자원·우수자원과의 차이점)
- 도로명 주소, 대표자 성명, 사업자번호, 이메일, 지하철 역 → 확인되지 않음.
- 카카오톡 채널·네이버 톡톡·예약 채널 → 운영 정보가 확인되지 않아 넣지 않았습니다. (GEO 전환 훅 4점 감점 사유)

### 이미지 출처
- `assets/img/hero-storefront.jpg`, `crane-grab.jpg`, `aluminum-profiles.jpg`, `copper-rods.jpg`, `copper-wire.jpg`, `cable-coils.jpg`, `stainless-containers.jpg`는 네이버 플레이스 시흥자원 **업체 등록 사진**(`ldb-phinf.pstatic.net`, 2026-10-12 ~ 2026-11-30 업로드분)을 내려받아 4:3으로 자르고 웹용으로 압축한 것입니다. `og-cover.jpg`는 히어로 사진(간판)을 1200×630으로 잘라 만든 OG 커버입니다.
- 갤러리 후보로 고른 사진 중 「폐전선 전문 매일」 세로 안내판(원본 1050×1400)은 4:3 크롭에서 문구가 잘려 제외하고 스테인리스 용기류 사진으로 대체했습니다. 원본 27장은 `scratch/gomulsang3/orig/siheung/`에 보관되어 있습니다.
- 간판 사진의 전화번호(010-3198-7019)는 플레이스 「전화번호 보기」 값과 동일하여 그대로 안내 전화로 사용했습니다.

---

## 3. 오토뉴스 스타일 구성 (기준 템플릿 구조·타이포 그대로)

- **헤더**: sticky 흰 바(72px) — 좌측 심볼 로고(`assets/logo.svg`, 34px · 모바일 28px) + `시흥자원` 워드마크 + 파란 사각 점, 세로 구분선 가로 메뉴 6개(소개·취급 품목·서비스 비교·사진·오시는 길·자주 묻는 질문), 우측 파란 전화 버튼 `010-3198-7019`
- **히어로**: 전체 폭 매장 사진 + 어두운 오버레이, 가운데 정렬 흰 워드마크 + 파란 점, 영문 대문자 letter-spaced eyebrow, 블루 밑줄 태그라인, 파란 버튼 + 아웃라인 버튼
- **핵심 정보 3칸 스트립**: HOURS / LOCATION / PARKING
- **섹션 머리**: 영문 eyebrow → 라이트 h2(38px) + 파란 라인 아이콘 → 우측 화살표 링크 → `#262626` 1px 실선
- **About(흰)** 2단 리드 그리드(리드 문장 + 업체 소개 원문 인용 + 버튼 / 사실 정보 6줄) → **Items(회색)** 4×2 취급 품목 카드 + 서비스 태그 스트립 + 「취급 품목별 매입 안내」 표 → **Service Compare(흰)** 비교표 → **Process(회색)** 큰 블루 번호 4단계 카드(01~04) → **Gallery(흰)** 3단 4:3 사진 6장 → **Location(회색)** 2단 패널(기본 정보 + 버스 정류장 5곳) → **다크 CTA 밴드**(CONTACT US) → **FAQ(흰)** `<details>` 8개 → **`#2B2D31` 다크 푸터**
- **모바일 360px**: 헤더 2줄(로고+전화 / 가로 스크롤 메뉴, non-sticky), 하단 고정 파란 전화 바, 비교표·품목표는 컨테이너 안 가로 스크롤 + 구분 열 sticky + 안내 문구
- **기준 템플릿과의 차이(디자인 토큰·컴포넌트는 동일)**:
  1. 이용 절차가 원본의 4단계라 `.process-grid`를 데스크톱 4열(960px 이하 2열, 600px 이하 1열)로 확장
  2. 원본의 「취급 품목별 매입 안내」 3열 표를 Items 섹션에 추가(표 2개 유지 — GEO 표 점수)
  3. 서비스 태그·푸터 공개 자료 링크를 `<ul>` 목록으로 구성
  4. 버스 정류장 이름이 긴 곳이 있어 모바일에서 `.bus-item` 줄바꿈 허용
  5. canonical은 템플릿과 같이 `.example` 절대 URL 자리표시자(`https://www.siheungjawon.example/`) 사용
- **주의사항 반영**: 페이지 본문에 `방문`·`출장`·`수거` 문구 0회 (방문수거 언급 없음, 원본과 동일) / 도로명 주소 「네이버 플레이스에 등록된 도로명 주소 없음」 표기 유지

---

## 4. 도메인 연결 시 교체 방법

현재 도메인이 정해지지 않아 예약 도메인 `https://www.siheungjawon.example/`을 자리표시자로 사용합니다.
**실제 도메인(예: `https://www.siheungjawon.co.kr/`)이 정해지면 아래를 한 번에 치환하세요.** (canonical·og:url·og:image·JSON-LD `@id`·robots.txt `Sitemap`·sitemap.xml `<loc>`·llms.txt 링크가 모두 같은 `.example` 도메인을 쓰므로 한 번에 바뀝니다.)

```bash
cd deliverables/siheung-geo-autonews
NEW="https://www.siheungjawon.co.kr"   # 실제 도메인으로 변경 (끝 슬래시 없이)
sed -i "s#https://www.siheungjawon.example#$NEW#g" index.html llms.txt robots.txt sitemap.xml
```

### 교체 대상 목록 (`www.siheungjawon.example` 검색)

| 파일 | 위치 | 현재 값 → 바꿀 값 |
|---|---|---|
| `index.html` | `<link rel="canonical">` | `https://www.siheungjawon.example/` → `https://도메인/` |
| `index.html` | `og:url` | `https://www.siheungjawon.example/` → `https://도메인/` |
| `index.html` | `og:image`, `twitter:image` | `https://www.siheungjawon.example/assets/img/og-cover.jpg` → `https://도메인/assets/img/og-cover.jpg` |
| `index.html` | JSON-LD `@graph`의 `@id`·`url`·`image` | `https://www.siheungjawon.example/...` → `https://도메인/...` |
| `robots.txt` | `Sitemap:` | `https://www.siheungjawon.example/sitemap.xml` → `https://도메인/sitemap.xml` |
| `sitemap.xml` | `<loc>` | `https://www.siheungjawon.example/` → `https://도메인/` |
| `llms.txt` | 주요 페이지·연락처 링크 | `https://www.siheungjawon.example/` → `https://도메인/` |

### 배포 체크리스트
1. 사이트를 **HTTPS**로 서비스하고 `http://도메인`은 `https://도메인`으로 301 리다이렉트합니다. (GEO 채점 HTTPS 4점)
2. `index.html`을 도메인 루트(`/`)에 두고, `robots.txt`·`llms.txt`·`sitemap.xml`·`assets/`가 같은 루트 경로로 접근되는지 확인합니다: `/robots.txt`, `/llms.txt`, `/sitemap.xml`, `/assets/img/og-cover.jpg`.
3. 서버가 `.txt`(text/plain; charset=utf-8), `.xml`(application/xml), `.svg`(image/svg+xml)를 올바른 타입으로 내려주는지 확인합니다.
4. 검색엔진에 사이트맵을 제출하고(네이버 서치어드바이저·Google Search Console), 배포 후 `apps/place-rank/app.py`의 GEO 진단을 실제 도메인으로 다시 돌려 점수를 확인합니다.
5. 네이버 플레이스에 웹사이트(홈페이지) URL을 연결하면 플레이스 → 홈페이지 신뢰 신호가 이어집니다. (플레이스 수정은 업체 계정 권한이 필요합니다.)

---

## 5. GEO v2 채점 실측 결과 (2026-12-28, 오토뉴스 버전)

`apps/place-rank/app.py`의 GEO v2 채점 로직(`_geo_get` / `_geo_scan_page` / `_geo_score`)을 로컬 HTTP 서버에 그대로 적용해 재측정했습니다. (검증 스크립트: `scratch/gomulsang3/run_geo_check_autonews.py`, 이 폴더의 `geo-check.json`)

| 측정 조건 | 점수 | 등급 |
|---|---|---|
| 로컬 HTTP 서버 (`http://127.0.0.1:8821/` 등) | **90 / 100** | **S** |
| 도메인 연결 후 시뮬레이션 (HTTPS + canonical 일치) | **96 / 100** | **S** |

> 원본 `deliverables/siheung-geo/`(로컬 92 / 도메인 시뮬 96)과 **도메인 연결 기준 점수는 동일한 96점(S)** 입니다. 로컬 점수가 90점인 것은 오토뉴스 템플릿과 같이 canonical을 `.example` 절대 URL로 둔 탓에 로컬 `127.0.0.1` 실행 시 canonical 항목이 3/5로 감점되고(http 0/4 포함) 실제 도메인에서 5/5·HTTPS 4/4가 되는 구조입니다.

### 영역별 (도메인 시뮬레이션 96점 기준)
| 영역 | 점수 | 비고 |
|---|---|---|
| ① AI 크롤러 접근성 | 25 / 25 | robots.txt 10/10, llms.txt 6/6(2,542자, 원본 승계), HTTPS 4/4, canonical 5/5 |
| ② 구조화 데이터·메타 | 25 / 25 | LocalBusiness+RecyclingCenter·WebSite·WebPage·Service×3·HowTo·FAQPage JSON-LD(원본 그대로), title 29자, description 144자, OG 3/3, H1 1개, H2 8·H3 15 |
| ③ 인용 친화 콘텐츠 구조 | 25 / 25 | 목록 4개, 표 2개(품목별 매입 안내 + 서비스 비교), FAQPage, 수치·단위 6곳 이상, 본문 약 4,543자 |
| ④ 신뢰·출처 신호 | 21 / 25 | 운영자 표기, 연락처(tel: 9곳), 주소, 발행·수정일(2026-12-28), 외부 근거 링크 10개, 이미지 alt 7/7(100%), 전환 훅 3/7 |

### 남은 감점 4점 (전환 훅) — 의도적으로 채우지 않음
- 카카오채널·카톡상담(2.5점), 네이버 톡톡·예약(1.5점)이 비어 있습니다.
- 시흥자원은 네이버 플레이스에 **톡톡·챗봇·카카오 채널이 등록되어 있지 않아** 없는 상담 채널을 지어내지 않았습니다.
- 대신 **전화(`tel:010-3198-7019`) 버튼을 헤더·히어로·About·Process 링크·Location·다크 CTA·푸터·모바일 하단 고정바**에 고정했고, “매입 상담 신청하기” 버튼으로 전화 상담으로 이어지게 했습니다.
- 톡톡·카카오채널을 실제로 개설하면 해당 문구·링크를 첫 화면에 추가해 100점(S)까지 올릴 수 있습니다.

---

## 6. 렌더 검증 (Playwright Chromium)

`360×800`(모바일, DPR 2)과 `1280×900`(데스크톱)을 렌더 확인했습니다. (검증 스크립트: `scratch/gomulsang3/render_check_autonews.py`, 이 폴더의 `render-check.json`)

| 항목 | 360px | 1280px |
|---|---|---|
| 콘솔 에러 | 0 | 0 |
| 페이지 에러 | 0 | 0 |
| 실패 요청(HTTP 4xx/5xx·requestfailed) | 0 | 0 |
| 가로 넘침 (`scrollWidth > clientWidth`) | 없음 (360 = 360) | 없음 (1280 = 1280) |
| 깨진 이미지 | 0 / 7 | 0 / 7 |
| 이미지 alt 누락 | 0 (7/7) | 0 (7/7) |
| 표·H1·H2·H3 | 표 2 · H1 1 · H2 8 · H3 15 | 동일 |
| 전화 링크 `tel:010-3198-7019` | 9곳 | 9곳 |
| 외부 링크 | 10곳 (네이버 플레이스 홈·지도, 도로명주소 안내시스템, 시청, 한국환경공단) | 동일 |
| 모바일 하단 고정바 / 데스크톱 내비 | flex / flex(가로 스크롤) | 숨김 / flex |

- `skip` 링크(본문 바로가기)는 템플릿과 같이 화면 왼쪽 밖(`left:-9999px`)에 두어 넘침 목록에 잡히지만 실제 가로 스크롤은 없습니다(기준 템플릿과 동일).
- 44px 미만 소형 탭 타깃은 360px에서 30개, 1280px에서 26개이며, 이는 기준 템플릿(모바일 내비 가로 스크롤 항목·인라인 텍스트 링크·푸터 링크 등)과 같은 구성입니다.
- 렌더 환경: 이 환경의 Playwright Chromium은 `LD_LIBRARY_PATH=/workspace/tmp/sysroot/usr/lib/x86_64-linux-gnu:/workspace/tmp/sysroot/lib/x86_64-linux-gnu`로 실행했습니다.

---

## 7. 참고 메모

- 시흥자원은 네이버 플레이스에 도로명 주소가 없어 「도로명 주소: 네이버 플레이스에 등록된 도로명 주소 없음」으로 표기했습니다. 지번 주소(경기 시흥시 정왕동 1507-7)만 확인값입니다.
- 시흥자원 소개 원문에는 방문수거(출장) 언급이 없어, 다른 업체와 달리 **“방문수거” 문구를 페이지 본문에 일절 쓰지 않았습니다** (오토뉴스 스타일 재구성에서도 동일).
- 히어로 사진 간판에 보이는 전화번호(010-3198-7019)는 플레이스 등록 번호와 동일합니다.
- 「확인한 공개 자료」의 공공기관 링크(시흥시청·한국환경공단·도로명주소 안내시스템)는 외부 근거 링크 신호용이며, 2026-12-28 현재 시흥시청·도로명주소 안내시스템·한국환경공단 모두 응답(200/302)을 확인했습니다.
- 오토뉴스 스타일 재구성에서 새로 만든 것은 레이아웃·CSS 뿐이며, 상호·주소·전화·영업시간·품목·사진·FAQ·버스 정류장·좌표·JSON-LD는 모두 원본 `deliverables/siheung-geo/`에서 그대로 옮겼습니다.
- 외부 배포·Replit 업로드·네이버 플레이스 수정은 하지 않았습니다.
