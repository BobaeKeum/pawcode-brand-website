# PETHROOM 스타일 디자인 가이드

> 참고 사이트: https://pethroom.com/
> 반려동물용품 프리미엄 브랜드 웹사이트 구축을 위한 디자인 시스템

---

## 1. 디자인 철학

**키워드**: 프리미엄 · 큐레이션 · 미니멀 · 따뜻함

- 장식보다 **여백과 타이포그래피**로 격을 만든다
- 색은 아끼고, 이미지가 주인공이 되게 한다
- "상품 카탈로그"가 아닌 "브랜드 매거진"처럼 보이게 한다

### 1.1 타겟 고객

- **국적 / 언어**: 한국인 (한국어 사용자)
- **연령대**: 20–50대
- **프로필**: 반려동물 보호자 (견·묘 양육자 중심, 프리미엄 지출 의향 있음)
- **함의**: 한국어 가독성과 인지 부하가 최우선. 영문이 멋져 보여도 *기능*을 가리면 안 된다.

### 1.2 언어 사용 원칙 (Copy Policy)

> **대원칙: 사용자가 "읽고 행동해야 하는" 모든 텍스트는 한국어로 쓴다.**
> 영문은 브랜드 분위기를 만드는 *장식적 요소*로만 제한한다.

| 영역 | 언어 | 이유 |
|---|---|---|
| **Global Navigation** (SHOP, CURATION 등) | **한국어 필수** | 사용자 탐색 경로 — 인지 비용 0이 되어야 함 |
| **버튼 / CTA** (쇼핑하기, 가입하기, 담기 등) | **한국어 필수** | 행동 유도 텍스트는 모호하면 전환율 하락 |
| **카테고리·필터·정렬** | **한국어 필수** | 기능성 UI |
| **에러·안내·토스트** | **한국어 필수** | 사용성 핵심 |
| **상품명·브랜드명** | 원문 유지 가능 | 고유명사는 영문 허용 |
| **섹션 Eyebrow 소타이틀** (`— MANIFESTO`) | 영문 허용 | 장식적 가이드 라벨 |
| **Hero 슬로건·브랜드 메시지** | 한국어 주 + 영문 보조 | 감성 전달에 영문 세리프가 보태는 분위기는 *부차적* 요소로만 |
| **푸터 섹션 제목** (CUSTOMER CARE 등) | **한국어 필수** | 정보 탐색 UI |
| **프레스/어워드 로고** | 영문 허용 | 고유명사 |

**구체 규칙**
- 네비 항목은 반드시 한글. `SHOP` → `쇼핑`, `JOURNAL` → `저널/매거진`, `ABOUT` → `브랜드`
- 버튼 라벨은 한글 동사형. `SHOP THE COLLECTION` → `컬렉션 보기`, `BECOME A MEMBER` → `멤버십 가입하기`
- Hero 헤드라인은 **한글이 1차, 영문은 서브**. 한글만 봐도 의미가 전달돼야 함
- 영문 eyebrow는 허용하되, 바로 아래에 한글 부제를 필수로 동반
- 한 화면에서 행동 요소(버튼·링크)의 **90% 이상은 한글이어야** 함

---

## 2. 컬러 시스템

### 2.1 팔레트

| 토큰 | HEX | 용도 |
|---|---|---|
| `--color-bg` | `#FFFFFF` | 기본 배경 |
| `--color-surface` | `#F7F5F1` | 섹션 구분 베이지 |
| `--color-surface-alt` | `#FAF8F4` | 카드 배경 |
| `--color-text` | `#111111` | 제목, 가격 |
| `--color-text-sub` | `#666666` | 본문·설명 |
| `--color-text-muted` | `#999999` | 메타·캡션 |
| `--color-border` | `#EEEEEE` | 구분선, 카드 보더 |
| `--color-point` | `#C9A96A` | 포인트 (웜 골드) |
| `--color-sale` | `#E23C3C` | 할인율, 세일 |
| `--color-star` | `#F5B301` | 별점 |
| `--color-dark` | `#1A1A1A` | 푸터 배경, Primary 버튼 |

### 2.2 사용 규칙

- 화면 안에 **채도 높은 색은 1개 이하**
- 포인트 컬러는 VIP·프로모션·CTA 강조에만 제한 사용
- 할인율(빨강)과 포인트(골드)를 한 화면에서 동시 강조하지 않기

---

## 3. 타이포그래피

### 3.1 폰트 패밀리

```css
--font-ko: 'Pretendard', -apple-system, 'Apple SD Gothic Neo', sans-serif;
--font-en: 'Playfair Display', 'Times New Roman', serif;  /* 브랜드 슬로건용 */
--font-en-body: 'Inter', 'Helvetica Neue', sans-serif;    /* 영문 본문 */
```

### 3.2 타입 스케일

| 단계 | Size / Weight / Line-height | 용도 |
|---|---|---|
| Display | 56 / 700 / 1.2 | Hero 헤드라인 |
| H1 | 40 / 700 / 1.25 | 페이지 타이틀 |
| H2 | 32 / 700 / 1.3 | 섹션 타이틀 |
| H3 | 22 / 600 / 1.4 | 서브 타이틀 |
| Body L | 16 / 400 / 1.7 | 본문 |
| Body | 14 / 400 / 1.7 | 기본 텍스트 |
| Caption | 12 / 400 / 1.5 | 메타, 라벨 |
| Price | 18 / 700 / 1.2 | 가격 강조 |

### 3.3 자간

- 한글: `letter-spacing: -0.01em`
- 영문 대문자 헤드라인: `letter-spacing: 0.05em` (여유있게)

---

## 4. 레이아웃 시스템

### 4.1 그리드

```css
--container-max: 1280px;
--container-padding: 40px;  /* desktop */
--container-padding-mobile: 20px;

--grid-gap: 24px;
--grid-gap-lg: 32px;
```

- **데스크톱**: 상품 4컬럼 / 카테고리 6~8컬럼
- **태블릿**: 상품 3컬럼
- **모바일**: 상품 2컬럼

### 4.2 섹션 간격

| 상황 | 값 |
|---|---|
| 섹션 vertical padding (desktop) | 100–120px |
| 섹션 vertical padding (mobile) | 60px |
| 헤더 높이 | 72–80px |
| 카드 gap | 24px |

### 4.3 Radius & Shadow

```css
--radius-none: 0;        /* 상품 카드, 버튼 기본 */
--radius-sm: 4px;        /* 태그, 뱃지 */
--radius-md: 8px;        /* 모달, 인풋 */
--radius-full: 999px;    /* 필 버튼 */

--shadow-sm: 0 2px 8px rgba(0,0,0,0.04);
--shadow-md: 0 8px 24px rgba(0,0,0,0.06);
```

> Pethroom 스타일은 **각진(radius: 0)** 형태가 디폴트. 라운드는 뱃지·필터 정도만.

---

## 5. 섹션 구성 (메인)

```
┌─────────────────────────────┐
│ 1. Top Promo Bar            │  얇은 공지 띠
├─────────────────────────────┤
│ 2. Global Nav               │  로고·메뉴·유틸
├─────────────────────────────┤
│ 3. Hero Slider              │  풀블리드 비주얼 + 짧은 카피
├─────────────────────────────┤
│ 4. Brand Manifesto          │  "THE REASON WE EXIST"
├─────────────────────────────┤
│ 5. Press / Award Strip      │  신뢰 요소
├─────────────────────────────┤
│ 6. VIP 멤버십 배너          │  구독 유도
├─────────────────────────────┤
│ 7. Best Seller              │  상품 4~6
├─────────────────────────────┤
│ 8. New Arrival              │  상품 4~6
├─────────────────────────────┤
│ 9. Curation                 │  특정 라인업 큐레이션
├─────────────────────────────┤
│ 10. App / Community         │  PETHROOM FRIENDS
├─────────────────────────────┤
│ 11. IoT Products            │  스마트 디바이스
├─────────────────────────────┤
│ 12. CSR                     │  사회공헌 이야기
├─────────────────────────────┤
│ 13. Footer                  │  정책·회사정보
└─────────────────────────────┘
```

---

## 6. 컴포넌트 패턴

### 6.1 Header

- 높이 80px, 배경 `#FFFFFF`, 하단 1px `--color-border`
- 로고 좌측 / 메인 메뉴 중앙 / 유틸 아이콘 우측
- 스크롤 시 `backdrop-filter: blur(12px)` + 반투명 흰색

### 6.2 Hero

- 풀블리드 이미지 (height 100vh 또는 최소 640px)
- 좌측 하단 텍스트 블록: 영문 헤드라인 + 한글 부제 + CTA
- 오버레이는 최소, 텍스트가 안 읽힐 때만 좌측 그라디언트

### 6.3 Product Card

```
┌─────────────┐
│             │  ← 1:1 이미지, 배경 #F7F5F1
│   [이미지]  │
│             │
└─────────────┘
브랜드 (12px, #999)
상품명 (15px, #111, 2줄까지)
★ 4.9 (128)  (12px, #999)
29,000원 (line-through, #999)
23,000원 (16px, #111, bold)
VIP 20,700원 (13px, #C9A96A)
```

- 카드 radius: 0
- 이미지 hover 시 `scale(1.03)` + 200ms transition
- 카드 자체에는 그림자 없음 (공간감은 여백으로)

### 6.4 Button

| 유형 | 스타일 |
|---|---|
| Primary | `bg:#111; color:#fff; padding:16px 32px; radius:0;` |
| Secondary | `border:1px solid #111; bg:transparent; color:#111;` |
| Ghost | `bg:transparent; color:#111; underline on hover` |
| Icon | 40×40, 라인 아이콘, hover 시 `bg:#F7F5F1` |

- hover: `opacity: 0.85` 또는 배경 반전
- transition: `all 200ms ease`

### 6.5 Banner / Promo

- 풀블리드 이미지 좌 50% + 텍스트 우 50% (교차 배치)
- 또는 이미지 배경 + 좌측 텍스트 블록
- 텍스트: 영문 타이틀(대문자·세리프) → 한글 카피 → CTA

### 6.6 Tag / Badge

```css
.tag {
  padding: 4px 10px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
.tag--new  { background: #111; color: #fff; }
.tag--sale { background: #E23C3C; color: #fff; }
.tag--vip  { background: #C9A96A; color: #fff; }
```

### 6.7 Footer

- 배경 `#1A1A1A`, 텍스트 `#BFBFBF`
- 4컬럼: 고객센터 / 회사정보 / 정책 / 소셜
- 하단 사업자 정보(작게, `#777`)
- 여백 크게 (top padding 80px)

---

## 7. 모션 & 인터랙션

- **페이드인**: 스크롤 진입 시 `opacity 0→1, translateY 20px→0`, 600ms
- **이미지 hover**: `scale(1.03)`, 400ms ease
- **버튼 hover**: `opacity 0.85` 또는 배경 반전, 200ms
- **과한 패럴랙스·바운스 지양**

---

## 8. 이미지 가이드

- 자연광, 낮은 채도, 부드러운 그림자
- 반려동물 단독샷 < **반려동물 + 공간/생활 컨텍스트샷**
- 배경은 베이지·우드톤·화이트 계열로 통일
- 사진 비율: Hero 16:9 또는 3:2 / 상품 1:1 / 라이프스타일 4:5

---

## 9. 접근성 & 반응형

- 본문 대비비 4.5:1 이상 (`#666` on `#FFF` 통과)
- 터치 타겟 최소 44×44px
- 브레이크포인트: `1280 / 960 / 640 / 420`
- 포커스 링: `outline: 2px solid #C9A96A; outline-offset: 2px;`

---

## 10. CSS 변수 스타터

```css
:root {
  /* Color */
  --color-bg: #FFFFFF;
  --color-surface: #F7F5F1;
  --color-surface-alt: #FAF8F4;
  --color-text: #111111;
  --color-text-sub: #666666;
  --color-text-muted: #999999;
  --color-border: #EEEEEE;
  --color-point: #C9A96A;
  --color-sale: #E23C3C;
  --color-star: #F5B301;
  --color-dark: #1A1A1A;

  /* Typography */
  --font-ko: 'Pretendard', -apple-system, sans-serif;
  --font-en: 'Playfair Display', serif;
  --font-en-body: 'Inter', sans-serif;

  /* Layout */
  --container-max: 1280px;
  --container-padding: 40px;
  --grid-gap: 24px;
  --section-py: 120px;

  /* Radius */
  --radius-none: 0;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-full: 999px;

  /* Shadow */
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.04);
  --shadow-md: 0 8px 24px rgba(0,0,0,0.06);

  /* Motion */
  --ease: cubic-bezier(0.4, 0, 0.2, 1);
  --duration: 200ms;
}

@media (max-width: 960px) {
  :root {
    --container-padding: 20px;
    --section-py: 60px;
  }
}
```

---

## 11. 복제 시 체크리스트

- [ ] 배경은 화이트, 섹션 구분은 베이지 `#F7F5F1`
- [ ] 포인트 컬러 단 1개 (웜 골드)
- [ ] 버튼은 각진 형태 + 검정 디폴트
- [ ] 상품 카드에 3단 가격(정가 / 할인가 / VIP) 표기
- [ ] 섹션마다 영문 타이틀 + 한글 부제 패턴
- [ ] 애니메이션은 페이드·스케일 이내로 절제
- [ ] 여백 과감하게 (섹션 padding 100px+)
- [ ] 이미지 비율 통일 (상품 1:1)
