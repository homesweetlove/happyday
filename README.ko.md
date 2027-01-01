<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — 인터랙티브 모바일 생일 축하 페이지

**Next.js, React, TypeScript로 만든 모바일 우선 인터랙티브 생일 카드(생일 축하 웹페이지 · 모바일 생일 초대장)입니다.** 받는 사람은 초대장을 열고, CSS로 그린 생일 케이크 촛불을 눌러 끄고, 배달 라이더 애니메이션을 본 뒤, 생일 메시지와 복사 버튼이 있는 카카오톡 선물코드를 확인합니다.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **라이브 데모:** https://happyday-eta.vercel.app

## 기능

- **네 장면의 생일 흐름** — 인트로 알림 → 케이크 → 배달 → 축하. 하나의 React `useState` 단계(`intro` | `cake` | `delivery` | `celebrate`)로 진행됩니다.
- **눌러서 끄는 촛불** — 케이크, 촛불, 불꽃, 빛, 연기는 CSS로 그립니다. 불꽃을 누르면 꺼짐과 연기 애니메이션이 재생됩니다.
- **햅틱 피드백** — 지원 기기에서는 Vibration API로 35 ms 동안 짧게 진동합니다.
- **배달 애니메이션** — 배달 라이더 이미지(`public/delivery-rider.png`)가 속도선과 함께 화면을 가로지른 뒤, 공개 전에 "선물이 도착했어요 ✓"가 나타납니다.
- **컨페티 축하** — 마지막 화면에서 애니메이션 컨페티 34개가 떨어집니다.
- **선물코드 카드** — 선물명, 선물코드, 등록 기한, 그리고 카카오톡 선물함 → 선물코드 등록 단계를 보여 줍니다.
- **선물코드 복사** — Clipboard API로 `GIFT_CODE`를 복사하고 1.8 s 동안 "복사했어 ✓"를 표시합니다.
- **등록 링크** — **선물 등록하러 가기**가 `GIFT_URL`을 새 탭에서 엽니다.
- **다시 보기** — **촛불 다시 켜기**가 케이크 장면으로 돌아갑니다.
- **모바일 레이아웃** — 페이지 너비는 최대 480 px이며, 420 px 미만에서는 더 좁은 레이아웃을 쓰고 `prefers-reduced-motion`을 지원합니다.
- **백엔드 없음** — API 키, 데이터베이스, 서버 로직이 없으며 정적 Next.js 앱으로 배포할 수 있습니다.

이 프로젝트는 개인용 축하 페이지이며, 초대장 편집기나 선물 전송 서비스가 아닙니다.

## 장면 흐름

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| 장면 | 동작 |
| --- | --- |
| **1. 인트로** | 생일 알림이 받는 사람에게 **열어보기**를 누르도록 안내합니다 |
| **2. 케이크** | CSS로 그린 생일 케이크가 나타나고, 촛불을 누르면 불꽃이 꺼집니다 |
| **3. 배달** | 배달 라이더 일러스트가 약 4.8초 동안 화면을 가로지릅니다 |
| **4. 축하** | 받는 사람 이름, 생일 메시지, 선물명, 선물코드, 기한, 등록 링크가 나타납니다 |

## 빠른 시작

**필요 환경:** Next.js 16과 호환되는 Node.js, 그리고 npm.

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

`http://localhost:3000`을 엽니다. 프로덕션 빌드:

```bash
npm run build
npm run start
```

## 축하 메시지 개인화

[`app/page.tsx`](./app/page.tsx) 상단의 상수를 수정합니다.

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| 상수 | 사용 위치 |
| --- | --- |
| `RECIPIENT` | 마지막 축하 문구의 이름, `{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | 카드에 표시되고 **코드 복사**로 복사되는 선물코드 |
| `GIFT_NAME` | 선물 카드의 선물 제목 |
| `GIFT_EXPIRES` | **등록 기한**으로 표시되는 등록 마감 |
| `GIFT_URL` | **선물 등록하러 가기**의 대상. 전체 `https://` URL을 사용합니다 |

생일 축하 문구를 바꾸려면 `app/page.tsx`의 `celebrate` 섹션 텍스트를 수정합니다. 라이더 이미지는 [`public/delivery-rider.png`](./public/delivery-rider.png)이고, 스타일과 애니메이션은 [`app/globals.css`](./app/globals.css)에 있습니다.

> **참고:** 이전 README에는 `GIFT_IMAGE` 상수와 쿠폰 이미지 교체가 설명되어 있었습니다. 현재 페이지는 `GIFT_IMAGE`를 사용하지 **않으며**, 선물코드와 등록 링크를 보여 줍니다. `public/gifticon-placeholder.svg`와 `public/delivery-rider.svg`는 저장소에 남아 있지만, `app/page.tsx`는 `delivery-rider.png`만 렌더링합니다.

## Vercel로 배포

1. 저장소를 포크하거나 클론한 뒤, 자리표시자 축하 문구와 선물 값을 바꿉니다.
2. GitHub 저장소를 Vercel로 가져오고 `main` 브랜치를 선택합니다.
3. **Next.js** 프레임워크 프리셋을 사용하고, 기본 빌드 및 출력 설정은 그대로 둡니다.
4. 배포된 URL을 휴대폰에서 열고 간격, 애니메이션, 복사 버튼, 등록 링크를 확인합니다.

## 공유하기 전에

- **페이지를 열 수 있는 사람은 선물코드와 링크도 읽을 수 있습니다.** `app/page.tsx`의 값은 아직 화면에 보이지 않더라도 배포된 사이트에 포함됩니다.
- 사용 가능한 선물코드를 공개 저장소에 커밋하지 마세요. 개인화된 빌드는 비공개 채널로 공유하세요.
- 링크와 기한이 맞는지 확인하세요. 이 페이지는 선물을 검증하거나 등록하지 않습니다.
- 복사 버튼은 Clipboard API 지원과 권한이 필요하며, 일반적으로 HTTPS 또는 localhost에서 사용할 수 있습니다.
- 페이지 메타데이터는 `robots: noindex, nofollow`로 설정되어 있어, 배포된 축하 페이지는 검색 엔진에 색인되지 않도록 되어 있습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프레임워크 | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| 언어 | TypeScript `^5.9.0` (strict) |
| 스타일 | 키프레임 애니메이션이 있는 일반 CSS (`app/globals.css`) |
| 브라우저 API | Vibration API, Clipboard API |
| 호스팅 | Vercel |

## 저장소 구조

```text
happyday/
├── app/
│   ├── page.tsx                  # Four-scene birthday interaction and gift constants
│   ├── globals.css               # Layout, cake drawing and animations
│   └── layout.tsx                # Metadata (noindex) and root layout
├── public/
│   ├── delivery-rider.png        # Rider image used in the delivery scene
│   ├── delivery-rider.svg        # Not rendered by the current page
│   └── gifticon-placeholder.svg  # Legacy placeholder, not rendered
├── package.json
├── tsconfig.json
├── README.md
├── README.ko.md
├── README.ja.md
├── README.zh-CN.md
├── README.es.md
├── README.de.md
└── README.fr.md
```
