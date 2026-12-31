<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — インタラクティブなモバイル誕生日グリーティングページ

**Next.js、React、TypeScript で作ったモバイルファーストのインタラクティブな誕生日カード（생일 축하 웹페이지 · 모바일 생일 초대장）です。** 受け取る人は招待を開き、CSS で描いたバースデーケーキのろうそくをタップして消し、配達ライダーのアニメーションを見たあと、誕生日メッセージとコピーボタン付きの KakaoTalk ギフトコード（카카오톡 선물코드）を確認します。

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **ライブデモ:** https://happyday-eta.vercel.app

## 機能

- **4 シーンの誕生日フロー** — イントロ通知 → ケーキ → 配達 → お祝い。単一の React `useState` フェーズ（`intro` | `cake` | `delivery` | `celebrate`）で進みます。
- **タップして消すろうそく** — ケーキ、ろうそく、炎、光、煙は CSS で描画します。炎をタップすると消火と煙のアニメーションが再生されます。
- **触覚フィードバック** — 対応端末では Vibration API により 35 ms の短い振動があります。
- **配達アニメーション** — 配達ライダー画像（`public/delivery-rider.png`）がスピード線とともに画面を横切り、表示の前に "선물이 도착했어요 ✓" が現れます。
- **紙吹雪のお祝い** — 最終画面でアニメーションする紙吹雪が 34 個降ります。
- **ギフトコードカード** — ギフト名、ギフトコード、登録期限、および 카카오톡 선물함 → 선물코드 등록 の手順を表示します。
- **ギフトコードのコピー** — Clipboard API で `GIFT_CODE` をコピーし、1.8 s のあいだ "복사했어 ✓" を表示します。
- **登録リンク** — **선물 등록하러 가기** が `GIFT_URL` を新しいタブで開きます。
- **再生** — **촛불 다시 켜기** でケーキのシーンに戻ります。
- **モバイルレイアウト** — ページ幅は最大 480 px で、420 px 未満ではより詰めたレイアウトになり、`prefers-reduced-motion` をサポートします。
- **バックエンドなし** — API キー、データベース、サーバーロジックはなく、静的な Next.js アプリとしてデプロイできます。

これは個人向けのグリーティングページであり、招待状エディターやギフト配送サービスではありません。

## シーンフロー

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| シーン | 内容 |
| --- | --- |
| **1. Intro** | 誕生日通知が、受け取る人に **열어보기** をタップするよう案内します |
| **2. Cake** | CSS で描いたバースデーケーキが現れ、ろうそくをタップすると炎が消えます |
| **3. Delivery** | 配達ライダーのイラストが約 4.8 秒かけて画面を横切ります |
| **4. Celebration** | 受け取る人の名前、誕生日メッセージ、ギフト名、ギフトコード、期限、登録リンクが表示されます |

## クイックスタート

**要件:** Next.js 16 と互換性のある Node.js、および npm。

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

`http://localhost:3000` を開きます。本番ビルド:

```bash
npm run build
npm run start
```

## グリーティングのパーソナライズ

[`app/page.tsx`](./app/page.tsx) 先頭の定数を編集します。

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| 定数 | 使われる場所 |
| --- | --- |
| `RECIPIENT` | 最後のグリーティングの名前、`{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | カードに表示され、**코드 복사** でコピーされるギフトコード |
| `GIFT_NAME` | ギフトカード上のギフトタイトル |
| `GIFT_EXPIRES` | **등록 기한** として表示される登録期限 |
| `GIFT_URL` | **선물 등록하러 가기** の遷移先。完全な `https://` URL を使います |

誕生日のメッセージを書き換えるには、`app/page.tsx` の `celebrate` セクションのテキストを編集します。ライダー画像は [`public/delivery-rider.png`](./public/delivery-rider.png) で、スタイルとアニメーションは [`app/globals.css`](./app/globals.css) にあります。

> **注:** 以前の README では `GIFT_IMAGE` 定数とクーポン画像の差し替えが説明されていました。現在のページは `GIFT_IMAGE` を**使いません**。ギフトコードと登録リンクを表示します。`public/gifticon-placeholder.svg` と `public/delivery-rider.svg` はリポジトリに残っていますが、`app/page.tsx` が描画するのは `delivery-rider.png` だけです。

## Vercel でデプロイ

1. リポジトリをフォークまたはクローンし、プレースホルダーのグリーティングとギフトの値を置き換えます。
2. GitHub リポジトリを Vercel にインポートし、`main` ブランチを選択します。
3. **Next.js** フレームワークプリセットを使い、デフォルトのビルドおよび出力設定はそのままにします。
4. デプロイした URL をスマートフォンで開き、余白、アニメーション、コピーボタン、登録リンクを確認します。

## 共有する前に

- **ページを読み込める人は、ギフトコードとリンクも読めます。** `app/page.tsx` の値は、まだ画面に表示されていなくてもデプロイされたサイトに含まれます。
- 利用可能なギフトコードを公開リポジトリにコミットしないでください。パーソナライズしたビルドは非公開の経路で共有してください。
- リンクと期限が正しいか確認してください。このページはギフトを検証したり登録したりしません。
- コピーボタンには Clipboard API のサポートと権限が必要で、通常は HTTPS または localhost で利用できます。
- ページのメタデータは `robots: noindex, nofollow` に設定されているため、デプロイしたグリーティングは検索エンジンにインデックスされない想定です。

## 技術スタック

| 領域 | 技術 |
| --- | --- |
| フレームワーク | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| 言語 | TypeScript `^5.9.0` (strict) |
| スタイル | キーフレームアニメーション付きのプレーン CSS (`app/globals.css`) |
| ブラウザ API | Vibration API, Clipboard API |
| ホスティング | Vercel |

## リポジトリ構成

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
