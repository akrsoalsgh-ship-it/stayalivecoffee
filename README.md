# 스테이 얼라이브 홈페이지

남양주 덕소의 로스터리 카페 **스테이 얼라이브(Stay Alive Coffee Roasters)** 의 정적 홈페이지입니다.
네이버 스마트스토어(`smartstore.naver.com/stayalivecoffee`)에 실제 등록된 상품 7개와 매장 정보만으로 만들었습니다.

2026-12-07에 푸글렌 커피 코리아(`m.fuglencoffee.kr`) 스타일로 전면 리뉴얼했습니다.
풀블리드 사진, 넓은 여백, 작은 대문자 라벨, 제품 중심 그리드가 특징입니다.
리뉴얼 전(로우키 스타일) 화면은 `../stayalive-homepage-v2-lowkey/`에 백업해 두었습니다.

## 파일 구성

```
index.html          홈페이지 본문 (HTML + CSS + JS 모두 이 파일 하나)
game.html           홍보용 바리스타 미니게임 (index에서 링크하지 않음)
assets/
  hero-store.jpg    매장 외관 (히어로 풀블리드)
  barista-pourover.jpg 사장님 핸드드립 (가게 섹션 사각 이미지)
  stayalive-sketch-logo.jpg 매장 펜 스케치 (가게 섹션 도장 이미지)
  interior.jpg      매장 내부 (매장 섹션)
  cake-chestnut.jpg 보늬밤 치즈케이크 (매장 섹션)
  cafe-roastery.jpg 로스터 드럼 (원두 구매 섹션 아래 풀블리드)
  about-cupping.jpg 커핑 테이블 (페이지 마지막 풀블리드)
  about-roast.jpg   로스터에서 식는 원두 (현재 미사용 · 보관용)
  p-dakso.jpg       덕소 블랜드 패키지 (200g·500g·1kg)
  p-nana.jpg        나나파크 블랜드 패키지
  p-decaf.jpg       디카페인 블랜드 패키지
  p-drip.jpg        드립체어
```

## 보는 방법

`index.html` 파일을 브라우저로 열면 바로 보입니다. 별도 서버나 설치가 필요 없습니다.
(글꼴은 Google Fonts의 Noto Sans KR·Archivo·Cormorant Garamond·Gowun Batang을 불러오며, 인터넷이 없으면 시스템 글꼴로 표시됩니다.)

## 섹션 구조

| 순서 | id | 내용 |
|---|---|---|
| 히어로 | `top` | 매장 외관 사진, 영업 상태·시계(한국 시간 기준 자동) |
| 정보 띠 | — | 영업시간·주소·연락처 3칸 |
| 01 | `about` | 가게 소개, 스케치, 핸드드립 사진 |
| 02 | `beans` | 원두 3종 라인업(덕소·나나파크·디카페인) |
| 03 | `store` | 스마트스토어 상품 7종, 전체/원두/드립·용품 필터 |
| 04 | `wholesale` | 카페·사무실 원두 납품, 샘플·상담, 전화·인스타 DM |
| 05 | `cafe` | 매장 소개와 내부·케이크 사진 |
| 06 | `menu` | 커피 8·시그니처 7·디저트 7, 가격 |
| 07 | `visit` | 주소·영업시간·전화·온라인, 구글 지도, 네이버·카카오맵 링크 |

## 수정할 곳

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 상품 가격·배송비 | `id="store"` 섹션 각 `article.prod`의 `prod-price` / `prod-meta` |
| 상품 문구 | 같은 `article`의 `prod-name` / `prod-note` |
| 메뉴와 가격 | `id="menu"` 섹션의 `menu-item` (시그니처는 `sig` 클래스) |
| 영업시간·전화·주소 | 히어로 아래 `.strip`, `id="visit"` 섹션, 하단 `footer.ft` |
| 영업 상태 판정 | 문서 끝 `<script>`의 `updateClock()` 안 `mins >= 480` 등 시간 값 |
| 지도 | `id="visit"` 섹션 `map-frame` 안의 `iframe` — 구글 지도 주소의 `q=` 검색어만 바꾸면 됩니다 |
| 매장 사진 | `assets/` 폴더의 같은 파일 이름으로 교체 |

## 배포

GitHub `akrsoalsgh-ship-it/stayalivecoffee`의 `main` 브랜치에 올리면 GitHub Pages
(`https://akrsoalsgh-ship-it.github.io/stayalivecoffee/`)로 자동 배포됩니다.
로컬 작업본은 `/workspace/stayalive-homepage/`, 배포 클론은 `/workspace/work-stayalive/`입니다.

## 데이터 기준

- 상품·가격·배송: 2026년 11월 28일 네이버 스마트스토어 조회 기준
- 매장 정보: 매장 등록 정보 기준 (상호, 주소, 전화, 영업시간)
- 원두 배합: 덕소 브라질 60% · 과테말라 25% · 콜롬비아 15% / 나나파크 에티오피아 워시드 75% · 내추럴 25% / 디카페인 브라질 100%
- 사진: 네이버 스마트스토어 「덕소 블랜드 200g」(상품번호 5370479267) 대표·상세 이미지 및 매장 게시 사진
- 지도: 구글 지도 임베드(API 키 불필요) — 네이버 지도·카카오맵 링크는 지도 아래 바에 있음
