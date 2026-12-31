<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — 交互式移动端生日祝福页

**使用 Next.js、React 和 TypeScript 构建的移动优先交互式生日卡片（생일 축하 웹페이지 · 모바일 생일 초대장）。** 收礼人打开邀请，点击用 CSS 绘制的生日蛋糕蜡烛将其吹灭，观看配送骑手动画，然后看到生日祝福语以及带复制按钮的 KakaoTalk 礼品码（카카오톡 선물코드）。

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **在线演示：** https://happyday-eta.vercel.app

## 功能

- **四幕生日流程** — 开场通知 → 蛋糕 → 配送 → 庆祝，由单个 React `useState` 阶段（`intro` | `cake` | `delivery` | `celebrate`）驱动。
- **点击吹灭蜡烛** — 蛋糕、蜡烛、火焰、光晕和烟雾均用 CSS 绘制；点击火焰会播放熄灭和烟雾动画。
- **触觉反馈** — 在支持的设备上通过 Vibration API 进行 35 ms 的短振动。
- **配送动画** — 配送骑手图片（`public/delivery-rider.png`）带着速度线穿过屏幕，随后在揭晓前出现 "선물이 도착했어요 ✓"。
- **彩纸庆祝** — 最终画面上有 34 片动画彩纸落下。
- **礼品码卡片** — 显示礼品名称、礼品码、登记截止日期，以及步骤 카카오톡 선물함 → 선물코드 등록。
- **复制礼品码** — 使用 Clipboard API 复制 `GIFT_CODE`，并显示 "복사했어 ✓" 持续 1.8 s。
- **兑换链接** — **선물 등록하러 가기** 会在新标签页中打开 `GIFT_URL`。
- **重播** — **촛불 다시 켜기** 返回蛋糕场景。
- **移动端布局** — 页面最大宽度为 480 px，在 420 px 以下使用更紧凑的布局，并支持 `prefers-reduced-motion`。
- **无后端** — 没有 API 密钥、数据库或服务器逻辑；可作为静态 Next.js 应用部署。

这是一个个人祝福页，不是邀请函编辑器，也不是礼品配送服务。

## 场景流程

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| 场景 | 发生的事情 |
| --- | --- |
| **1. Intro** | 生日通知邀请收礼人点击 **열어보기** |
| **2. Cake** | 出现用 CSS 绘制的生日蛋糕；点击蜡烛会熄灭火焰 |
| **3. Delivery** | 配送骑手插图大约用 4.8 秒穿过屏幕 |
| **4. Celebration** | 显示收礼人姓名、生日祝福、礼品名称、礼品码、截止日期和登记链接 |

## 快速开始

**要求：** 与 Next.js 16 兼容的 Node.js，以及 npm。

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

打开 `http://localhost:3000`。生产构建：

```bash
npm run build
npm run start
```

## 个性化祝福内容

编辑 [`app/page.tsx`](./app/page.tsx) 顶部的常量：

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| 常量 | 使用位置 |
| --- | --- |
| `RECIPIENT` | 最终祝福语中的名字，`{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | 显示在卡片上并由 **코드 복사** 复制的礼品码 |
| `GIFT_NAME` | 礼品卡片上的礼品标题 |
| `GIFT_EXPIRES` | 显示为 **등록 기한** 的登记截止日期 |
| `GIFT_URL` | **선물 등록하러 가기** 的目标；请使用完整的 `https://` URL |

若要改写生日祝福，请编辑 `app/page.tsx` 中 `celebrate` 部分的文本。骑手图片是 [`public/delivery-rider.png`](./public/delivery-rider.png)，样式和动画位于 [`app/globals.css`](./app/globals.css)。

> **注意：** 旧版 README 描述了 `GIFT_IMAGE` 常量以及优惠券图片替换。当前页面**不**使用 `GIFT_IMAGE`；它显示礼品码和登记链接。`public/gifticon-placeholder.svg` 和 `public/delivery-rider.svg` 仍在仓库中，但 `app/page.tsx` 只渲染 `delivery-rider.png`。

## 使用 Vercel 部署

1. Fork 或克隆仓库，并替换占位的祝福语和礼品值。
2. 将 GitHub 仓库导入 Vercel，并选择 `main` 分支。
3. 使用 **Next.js** 框架预设，并保留默认的构建和输出设置。
4. 在手机上打开已部署的 URL，检查间距、动画、复制按钮和登记链接。

## 分享之前

- **任何能加载该页面的人都可以读取礼品码和链接。** `app/page.tsx` 中的值即使尚未显示，也会随已部署的站点一起发布。
- 不要将可兑换的礼品码提交到公开仓库。请通过私密渠道分享个性化构建。
- 检查链接和截止日期是否正确；该页面不会验证或兑换礼品。
- 复制按钮需要 Clipboard API 支持和权限，通常在 HTTPS 或 localhost 上可用。
- 页面元数据设置了 `robots: noindex, nofollow`，因此已部署的祝福页不应被搜索引擎收录。

## 技术栈

| 领域 | 技术 |
| --- | --- |
| 框架 | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| 语言 | TypeScript `^5.9.0` (strict) |
| 样式 | 带关键帧动画的纯 CSS (`app/globals.css`) |
| 浏览器 API | Vibration API, Clipboard API |
| 托管 | Vercel |

## 仓库结构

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
