<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — Interactive Mobile Birthday Greeting Page

**A mobile-first interactive birthday card (생일 축하 웹페이지 · 모바일 생일 초대장) built with Next.js, React and TypeScript.** The recipient opens an invitation, taps a CSS-drawn birthday cake candle to blow it out, watches a delivery-rider animation, then sees the birthday message and a KakaoTalk gift code (카카오톡 선물코드) with a copy button.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **Live demo:** https://happyday-eta.vercel.app

## Features

- **Four-scene birthday flow** — intro notification → cake → delivery → celebration, driven by a single React `useState` phase (`intro` | `cake` | `delivery` | `celebrate`).
- **Tap-to-blow candle** — the cake, candle, flame, glow and smoke are drawn with CSS; tapping the flame plays the extinguish and smoke animation.
- **Haptic feedback** — a short 35 ms vibration via the Vibration API on devices that support it.
- **Delivery animation** — a delivery-rider image (`public/delivery-rider.png`) rides across the screen with speed lines, then "선물이 도착했어요 ✓" appears before the reveal.
- **Confetti celebration** — 34 animated confetti pieces fall on the final screen.
- **Gift code card** — shows the gift name, gift code, registration deadline, and the steps 카카오톡 선물함 → 선물코드 등록.
- **Copy gift code** — copies `GIFT_CODE` with the Clipboard API and shows "복사했어 ✓" for 1.8 s.
- **Redemption link** — **선물 등록하러 가기** opens `GIFT_URL` in a new tab.
- **Replay** — **촛불 다시 켜기** returns to the cake scene.
- **Mobile layout** — the page is capped at 480 px wide, with a tighter layout under 420 px and `prefers-reduced-motion` support.
- **No backend** — no API keys, database or server logic; deployable as a static Next.js app.

This is a personal greeting page, not an invitation editor or a gift-delivery service.

## Scene Flow

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| Scene | What happens |
| --- | --- |
| **1. Intro** | A birthday notification invites the recipient to tap **열어보기** |
| **2. Cake** | A CSS-drawn birthday cake appears; tapping the candle extinguishes the flame |
| **3. Delivery** | A delivery-rider illustration crosses the screen for about 4.8 seconds |
| **4. Celebration** | The recipient's name, birthday message, gift name, gift code, deadline and registration link appear |

## Quickstart

**Requirements:** Node.js compatible with Next.js 16, and npm.

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

Open `http://localhost:3000`. For a production build:

```bash
npm run build
npm run start
```

## Personalize the Greeting

Edit the constants at the top of [`app/page.tsx`](./app/page.tsx):

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| Constant | Where it is used |
| --- | --- |
| `RECIPIENT` | Name in the final greeting, `{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | Gift code shown on the card and copied by **코드 복사** |
| `GIFT_NAME` | Gift title on the gift card |
| `GIFT_EXPIRES` | Registration deadline shown as **등록 기한** |
| `GIFT_URL` | Target of **선물 등록하러 가기**; use a full `https://` URL |

To rewrite the birthday wishes, edit the text in the `celebrate` section of `app/page.tsx`. The rider image is [`public/delivery-rider.png`](./public/delivery-rider.png), and styling and animations live in [`app/globals.css`](./app/globals.css).

> **Note:** An older README described a `GIFT_IMAGE` constant and a coupon-image swap. The current page does **not** use `GIFT_IMAGE`; it shows a gift code and a registration link. `public/gifticon-placeholder.svg` and `public/delivery-rider.svg` are still in the repository, but `app/page.tsx` renders only `delivery-rider.png`.

## Deploy with Vercel

1. Fork or clone the repository and replace the placeholder greeting and gift values.
2. Import the GitHub repository into Vercel and select the `main` branch.
3. Use the **Next.js** framework preset and leave the default build and output settings.
4. Open the deployed URL on a phone and check spacing, animations, the copy button and the registration link.

## Before Sharing

- **Anyone who can load the page can read the gift code and link.** Values in `app/page.tsx` ship with the deployed site even when they are not visible yet.
- Do not commit a redeemable gift code to a public repository. Share a personalized build through a private channel.
- Check that the link and deadline are correct; the page does not validate or redeem a gift.
- The copy button needs Clipboard API support and permission, which is normally available on HTTPS or localhost.
- The page metadata sets `robots: noindex, nofollow`, so the deployed greeting is not meant to be indexed by search engines.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| Language | TypeScript `^5.9.0` (strict) |
| Styling | Plain CSS with keyframe animations (`app/globals.css`) |
| Browser APIs | Vibration API, Clipboard API |
| Hosting | Vercel |

## Repository Structure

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
