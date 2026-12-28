# 평화자원 GEO 홈페이지 — 오토뉴스 스타일 버전 (`deliverables/pyeonghwa-geo-autonews/`)

**안산 상록구 고물상 평화자원**의 GEO(AI 검색 인용) 홈페이지를 `deliverables/woori-geo-autonews/index.html`의 **오토뉴스 스타일**(`#F2F2F2` 배경 · `#FFFFFF` · `#1C69D4` 블루 포인트 · 직각 에디토리얼 레이아웃)로 다시 만든 버전입니다.

- 사실 정보·사진 10장·`llms.txt`·`robots.txt`·`sitemap.xml`은 검증 완료된 원본 **`deliverables/pyeonghwa-geo/`에서 그대로 승계**했습니다. (원본 폴더는 보존)
- 모든 정보는 2026-12-28 기준 **네이버 플레이스 평화자원(place id `37136696`, https://m.place.naver.com/place/37136696)** 공개 화면에서 확인한 내용만 사용했습니다.
- 동명 법인 **‘㈜평화자원’(군포·시흥, green-jawon.com)** 과는 다른 업체이며, 그쪽 정보·사진은 사용하지 않았습니다.
- 우리자원 내용·사진은 한 줄도 포함하지 않았습니다. (`우리자원|woori|0507-1458-2629|망우|중랑|봉화|삼룡사|금란교회|㈜평화자원|green-jawon` grep 결과 0건)

---

## 1. 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 메인 페이지 단일 HTML (CSS 인라인, 외부 CDN·웹폰트 없음). woori-geo-autonews의 CSS·섹션 골격 그대로 + 3곳 확장 규칙 |
| `assets/img/*.jpg` | `pyeonghwa-geo/assets/img/`의 실제 사진 10장(히어로 1 - 방문자 리뷰 외부 간판 사진, 갤러리 9 - 업체 사진 8 + 방문자 리뷰 1) + `og-cover.jpg` |
| `assets/logo.svg` · `assets/favicon.svg` | 심볼 로고(평화자원: 구조 블록 P + 블루 바, 네이비 `#0F172A`) = 파비콘(같은 SVG). 헤더 좌측 34px(모바일 28px) + 탭 아이콘 |
| `robots.txt` · `llms.txt` · `sitemap.xml` | 원본 그대로 승계 (도메인 자리표시자 `https://www.pyeonghwajawon.example`) |
| `preview-desktop.png` / `preview-desktop-full.png` | Playwright 1280×900 뷰포트 / 전체 페이지(1280×8164) |
| `preview-mobile.png` / `preview-mobile-full.png` | Playwright 360×800 @2x 뷰포트 / 전체 페이지(360×13704 CSS px) |
| `geo-check.json` | `apps/place-rank/app.py` GEO v2 채점 결과 (로컬·도메인 시뮬레이션) |
| `render-check.json` | Playwright 렌더 검증 원문 결과 |
| `README.md` | 이 문서 |

## 2. 오토뉴스 스타일 적용 내용

| 구성 | 적용 |
|---|---|
| 색·타이포 | 흰색/`#F2F2F2` 밴드 교차, `#1C69D4` 단일 포인트, `#262626`/`#111`/`#666` 텍스트, `#2B2D31` 다크 푸터·CTA, Pretendard 계열 산세리프, 모서리 0, 1px 헤어라인, 그림자 없음 |
| 헤더 | 흰 바탕 sticky 73px, 좌측 심볼 로고 34px(모바일 28px, `assets/logo.svg`) + 워드마크 `평화자원`+파란 사각 점, 가운데 세로 구분선 메뉴 6개, 우측 파란 전화 버튼 `031-401-0504` |
| 히어로 | 전체 폭 간판 사진 + 어두운 오버레이, eyebrow `ANSAN SANGNOK-GU · SCRAP & RECYCLING`, 워드마크 h1+파란 점, 태그라인 `폐전선·폐에어컨·구리·고철 최고가 매입`, 버튼 2개(전화 상담 · 네이버 톡톡 상담) |
| 핵심 정보 스트립 | `HOURS` 월~토 08:00~20:00 / `LOCATION` 경기 안산시 상록구 장상동 541-8 (육교 옆 오르막길 · 도로명 주소 미등록) / `PARKING` 주차 가능 (무료) |
| 섹션 머리 | 영문 대문자 eyebrow → 38px light h2 + 파란 라인 아이콘 → 우측 화살표 링크 → `#262626` 실선 |
| 취급 품목 | 3열 카드 그리드 ×6 (PURCHASE 01~05: 폐전선·폐에어컨·고철·구리·다양한 고물 + INQUIRY 단가 문의) + `함께 진행하는 서비스` 태그 스트립 |
| 서비스 비교 | 3열 비교표(`폐전선 매입` vs `폐에어컨 매입·처리`) + `요일별 영업시간` 표(총 2개 표). 모바일은 컨테이너 내 가로 스크롤 + 구분 열 sticky + 안내 문구 |
| 이용 절차 | 회색 밴드, 큰 파란 숫자 `01`~`04` 4열 카드 (전화·톡톡 상담 → 폐전선 종류·상태 확인 → 폐에어컨 전문 처리 → 자원으로 활용) |
| 사진 | 흰 밴드 3열 4:3 카드 9장(원본 갤러리 사진 그대로, alt·캡션 승계 — 방문자 리뷰 사진은 캡션에 명시) + `네이버 플레이스 보기` 링크 |
| 오시는 길 | 회색 밴드 2단 패널: 지번주소/도로명 미등록/찾아오는 길/전화/영업시간/주차(무료)/지하철 미표시 + 가까운 버스 정류장 6곳(도보 시간·거리) |
| CTA | `#2B2D31` 다크 밴드: CONTACT US → 제목 → 큰 전화번호 → 설명 → `전화 상담 신청하기` + `네이버 톡톡 상담` |
| FAQ | 흰 밴드 `<details>` 8개(JSON-LD FAQPage와 질문·답변 8/8 동일) |
| 푸터 | `#2B2D31` 다크: 워드마크, 인라인 SVG 링크(전화·톡톡·플레이스·지도·도로명주소 안내시스템), 운영자/지번·도로명/전화/영업시간/주차, 최종 업데이트 2026년 12월 28일 |
| 모바일 | 768px 이하 헤더 93px non-sticky(2줄), 하단 고정 파란 전화 바 57px, 비교표 가로 스크롤 안내 |

### woori-geo-autonews 골격에서 바뀐 점(내용 때문)
- 원본 섹션 구조·클래스명·CSS 값은 그대로 두고, 아래 확장 규칙만 추가했습니다.
  - `.process-grid.cols-4`: 검증된 4단계 절차(HowTo JSON-LD 4단계와 일치)를 4열(1200px 이하 2열, 768px 이하 1열)로 표시.
  - `.items-grid.cols-3`: 검증된 취급 품목 5개 + 단가 문의 = 6장 카드를 3열 2행(1200px 이하 2열, 768px 이하 1열)으로 표시.
  - `.compare-subtitle` + `.compare-table.hours-table`: `요일별 영업시간` 표를 같은 섹션에 추가(원본은 표 1개).
  - `.bus-name { min-width:0; overflow-wrap:anywhere }`, 768px 이하 `.bus-item { flex-wrap:wrap }`: 긴 정류장 이름 대비 360px 가로 넘침 방지.
- 원본 CSS 주석의 이전 업체명 표기(`woorijawon`)는 `brand name`으로 치환했습니다. 시각 규칙은 동일합니다.

## 3. GEO 유지 항목

- **JSON-LD**: 원본 `pyeonghwa-geo/index.html`의 `@graph`를 그대로 승계 — `LocalBusiness`+`RecyclingCenter`, `WebSite`, `WebPage`(datePublished/dateModified 2026-12-28), `Service`×3, `HowTo`(4단계), `FAQPage`(8문항). 모든 URL은 `https://www.pyeonghwajawon.example/` 자리표시자. 도로명 주소는 `additionalProperty`에 “네이버 플레이스 미등록(지번 주소로 안내)”으로만 기록.
- **meta/OG/Twitter/canonical**: 원본 title(35자)·description(103자)·keywords 승계, canonical 절대 URL `https://www.pyeonghwajawon.example/`, OG image `…/assets/img/og-cover.jpg`(1200×630), `meta author=평화자원`, `theme-color #1C69D4`, 인라인 SVG 파비콘(`평화`).
- **`llms.txt`·`robots.txt`·`sitemap.xml`**: 원본과 바이트 동일.
- **사진 대체 텍스트**: 이미지 10장 전부 alt 있음(10/10).

## 4. GEO v2 채점 실측 결과 (2026-12-28)

`apps/place-rank/app.py`의 GEO v2 채점 로직을 로컬 HTTP 서버에 그대로 적용(`_work/autonews3/geo_check.py`). 원문: `geo-check.json`

| 측정 조건 | 점수 | 등급 |
|---|---|---|
| 로컬 HTTP 서버 (`http://127.0.0.1:8822/`) | **92 / 100** | **S** |
| 도메인 연결 시뮬레이션 (HTTPS + `.example` 도메인 canonical 일치) | **98 / 100** | **S** |

### 영역별 (로컬 92점 기준)
| 영역 | 점수 | 비고 |
|---|---|---|
| ① AI 크롤러 접근성 | 19 / 25 | robots.txt 10/10, llms.txt 6/6, HTTPS 0/4(로컬 http), canonical 3/5(로컬에서 자리표시자 도메인과 불일치 → 배포 시 5/5) |
| ② 구조화 데이터·메타 | 25 / 25 | LocalBusiness+RecyclingCenter·FAQPage·Service·HowTo·WebPage 등 16타입, title 35자, description 103자, OG 3/3, H1 1개, H2 8·H3 13 |
| ③ 인용 친화 콘텐츠 구조 | 25 / 25 | 목록 2개, 표 2개, FAQPage, 수치·단위 19곳, 본문 약 3,994자 |
| ④ 신뢰·출처 신호 | 22.5 / 25 | 운영자 표기, 연락처, 주소, 발행·수정일, 외부 근거 링크 11개, 이미지 alt 10/10, 전환 훅 4.5/7 |

### 남은 감점 (의도적으로 채우지 않음)
- **카카오채널·카톡상담 2.5점** — 평화자원은 플레이스에 카카오 채널이 확인되지 않아 넣지 않았습니다.
- **HTTPS 4점 + 로컬 canonical 2점** — 로컬 http 측정값이며, 실제 도메인을 HTTPS로 배포하면 98점(S)이 됩니다.
- 네이버 톡톡은 실제 연결된 `talk.naver.com/w5uecs`를 히어로·CTA·오시는 길·푸터에 반영했습니다.

## 5. 렌더 검증 (Playwright Chromium)

원문: `render-check.json` — **전 항목 problems 없음**

| 항목 | 데스크톱 1280×900 | 모바일 360×800 @2x |
|---|---|---|
| 콘솔 에러 / pageerror / 실패 요청 | 0 / 0 / 0 | 0 / 0 / 0 |
| 가로 넘침 | `scrollWidth 1280 = clientWidth 1280` | `scrollWidth 360 = clientWidth 360` |
| 이미지 로드 / alt | 10/10, alt 10/10 | 10/10, alt 10/10 |
| 헤더 | 73px, sticky | 93px, relative(2줄) |
| 하단 고정 전화 바 | 없음(static) | `display:flex`, fixed, 57px |
| FAQ | `<details>` 8개, 클릭 시 열림 확인, 화면 질문 8/8 = JSON-LD 8/8 | 동일 |
| 링크 | `tel:031-401-0504` 10곳, 외부 링크 4곳(플레이스 홈·지도·톡톡·juso.go.kr) | 동일 |
| 금지어 검사 | 우리자원·㈜평화자원·green-jawon 0건, 카카오·당일정산 등 미확인 문구 0건 | 동일 |

- 캡처 환경: `LD_LIBRARY_PATH=/workspace/tmp/sysroot/usr/lib/x86_64-linux-gnu:/workspace/tmp/sysroot/lib/x86_64-linux-gnu` 로 `chromium_headless_shell-1259` 정상 기동.
- 스크린샷: `preview-desktop.png`, `preview-desktop-full.png`, `preview-mobile.png`, `preview-mobile-full.png`.

## 6. 확인된 사실만 사용 (네이버 플레이스 `37136696`, 2026-12-28)

- 상호 평화자원 / 고물상, 지번 경기 안산시 상록구 장상동 541-8, **도로명 주소는 플레이스 미등록** → 지번 주소로만 안내
- 전화 031-401-0504(일반 전화), 네이버 톡톡 `talk.naver.com/w5uecs`
- 영업시간 월~토 08:00~20:00(하루 12시간·주 6일), 매주 일요일 정기휴무
- 찾아오는 길: 육교 옆 오르막길 평화자원 / 주차 가능(무료) / 지하철역 미표시
- 품목·서비스: 폐전선(종류와 상태에 따라 가격 책정, 구리·알루미늄 등 금속 재활용), 폐에어컨(냉매가스 전문 처리·재활용), 고철·구리 등 다양한 고물 매입, 최고가 매입
- 버스 정류장 6곳(수암파출소·안산고등학교·안산초교·수암파출소건너편·수암동(시외버스)·안산동행정복지센터)과 도보 시간·거리
- 업체 안내 이미지에 보이는 별도 휴대전화 번호는 NAP 통일을 위해 `tel:`·본문에 쓰지 않음

### 지어내지 않은 것
- 매입 단가·가격표, 정산 시점·방식, 방문 견적 비용 → “공개된 고정 단가가 없어 전화 상담·현장 확인 후 안내”로만 표기
- 카카오톡 채널, 예약, 대표자, 사업자번호, 이메일, 도로명 주소 → 없음

## 7. 도메인 연결 시 교체

```bash
cd deliverables/pyeonghwa-geo-autonews
NEW="https://www.pyeonghwajawon.co.kr"   # 실제 도메인 (끝 슬래시 없이)
sed -i "s#https://www.pyeonghwajawon.example#$NEW#g" index.html llms.txt robots.txt sitemap.xml
```

교체 대상: canonical, `og:url`·`og:image`, `twitter:image`, JSON-LD의 `@id`·`url`·`image`, robots.txt `Sitemap:`, sitemap.xml `<loc>`, llms.txt 링크. 배포 후 HTTPS·도메인으로 GEO 진단을 다시 돌리면 98점(S)이 됩니다.

## 8. 하지 않은 일
- 외부 배포·Replit 업로드·네이버 플레이스 수정 없음.
- 기존 `deliverables/pyeonghwa-geo/` 원본은 수정하지 않았습니다.
