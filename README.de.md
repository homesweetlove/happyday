<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — Interaktive mobile Geburtstagsgrußseite

**Eine mobilorientierte interaktive Geburtstagskarte (생일 축하 웹페이지 · 모바일 생일 초대장), gebaut mit Next.js, React und TypeScript.** Die empfangende Person öffnet eine Einladung, tippt auf die Kerze eines mit CSS gezeichneten Geburtstagskuchens, um sie auszupusten, sieht eine Animation eines Lieferfahrers und danach die Geburtstagsnachricht sowie einen KakaoTalk-Geschenkcode (카카오톡 선물코드) mit Kopierschaltfläche.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **Live-Demo:** https://happyday-eta.vercel.app

## Funktionen

- **Geburtstagsablauf in vier Szenen** — Intro-Benachrichtigung → Kuchen → Lieferung → Feier, gesteuert durch eine einzelne React-`useState`-Phase (`intro` | `cake` | `delivery` | `celebrate`).
- **Kerze per Tippen auspusten** — Kuchen, Kerze, Flamme, Schein und Rauch sind mit CSS gezeichnet; ein Tippen auf die Flamme spielt die Lösch- und Rauchanimation ab.
- **Haptisches Feedback** — eine kurze Vibration von 35 ms über die Vibration API auf Geräten, die das unterstützen.
- **Lieferanimation** — ein Bild eines Lieferfahrers (`public/delivery-rider.png`) fährt mit Geschwindigkeitslinien über den Bildschirm, danach erscheint vor der Enthüllung "선물이 도착했어요 ✓".
- **Konfettifeier** — 34 animierte Konfettistücke fallen auf dem letzten Bildschirm.
- **Geschenkcode-Karte** — zeigt den Geschenknamen, den Geschenkcode, die Registrierungsfrist und die Schritte 카카오톡 선물함 → 선물코드 등록.
- **Geschenkcode kopieren** — kopiert `GIFT_CODE` mit der Clipboard API und zeigt 1.8 s lang "복사했어 ✓".
- **Einlöselink** — **선물 등록하러 가기** öffnet `GIFT_URL` in einem neuen Tab.
- **Wiederholen** — **촛불 다시 켜기** kehrt zur Kuchenszene zurück.
- **Mobiles Layout** — die Seite ist auf 480 px Breite begrenzt, unter 420 px gilt ein engeres Layout, und `prefers-reduced-motion` wird unterstützt.
- **Kein Backend** — keine API-Schlüssel, Datenbank oder Serverlogik; als statische Next.js-App bereitstellbar.

Dies ist eine persönliche Grußseite, kein Einladungseditor und kein Geschenklieferdienst.

## Szenenablauf

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| Szene | Was passiert |
| --- | --- |
| **1. Intro** | Eine Geburtstagsbenachrichtigung lädt die empfangende Person ein, auf **열어보기** zu tippen |
| **2. Cake** | Ein mit CSS gezeichneter Geburtstagskuchen erscheint; ein Tippen auf die Kerze löscht die Flamme |
| **3. Delivery** | Eine Illustration eines Lieferfahrers überquert den Bildschirm etwa 4.8 Sekunden lang |
| **4. Celebration** | Name der empfangenden Person, Geburtstagsnachricht, Geschenkname, Geschenkcode, Frist und Registrierungslink erscheinen |

## Schnellstart

**Voraussetzungen:** Node.js, das mit Next.js 16 kompatibel ist, und npm.

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

Öffne `http://localhost:3000`. Für einen Produktions-Build:

```bash
npm run build
npm run start
```

## Gruß personalisieren

Bearbeite die Konstanten am Anfang von [`app/page.tsx`](./app/page.tsx):

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| Konstante | Verwendung |
| --- | --- |
| `RECIPIENT` | Name im abschließenden Gruß, `{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | Geschenkcode, der auf der Karte angezeigt und mit **코드 복사** kopiert wird |
| `GIFT_NAME` | Geschenktitel auf der Geschenkkarte |
| `GIFT_EXPIRES` | Registrierungsfrist, angezeigt als **등록 기한** |
| `GIFT_URL` | Ziel von **선물 등록하러 가기**; verwende eine vollständige `https://`-URL |

Um die Geburtstagswünsche umzuschreiben, bearbeite den Text im Abschnitt `celebrate` von `app/page.tsx`. Das Fahrerbild ist [`public/delivery-rider.png`](./public/delivery-rider.png), Styling und Animationen liegen in [`app/globals.css`](./app/globals.css).

> **Hinweis:** Eine ältere README beschrieb eine Konstante `GIFT_IMAGE` und den Austausch eines Coupon-Bildes. Die aktuelle Seite verwendet `GIFT_IMAGE` **nicht**; sie zeigt einen Geschenkcode und einen Registrierungslink. `public/gifticon-placeholder.svg` und `public/delivery-rider.svg` liegen weiterhin im Repository, aber `app/page.tsx` rendert nur `delivery-rider.png`.

## Mit Vercel bereitstellen

1. Forke oder klone das Repository und ersetze die Platzhalterwerte für Gruß und Geschenk.
2. Importiere das GitHub-Repository in Vercel und wähle den Branch `main`.
3. Verwende das Framework-Preset **Next.js** und belasse die Standardwerte für Build und Ausgabe.
4. Öffne die bereitgestellte URL auf einem Telefon und prüfe Abstände, Animationen, die Kopierschaltfläche und den Registrierungslink.

## Vor dem Teilen

- **Wer die Seite laden kann, kann auch den Geschenkcode und den Link lesen.** Werte in `app/page.tsx` werden mit der bereitgestellten Website ausgeliefert, auch wenn sie noch nicht sichtbar sind.
- Committe keinen einlösbaren Geschenkcode in ein öffentliches Repository. Teile einen personalisierten Build über einen privaten Kanal.
- Prüfe, ob Link und Frist stimmen; die Seite validiert oder löst kein Geschenk ein.
- Die Kopierschaltfläche benötigt Unterstützung und Berechtigung der Clipboard API, die normalerweise unter HTTPS oder localhost verfügbar ist.
- Die Seitenmetadaten setzen `robots: noindex, nofollow`, daher soll der bereitgestellte Gruß nicht von Suchmaschinen indexiert werden.

## Tech-Stack

| Bereich | Technologie |
| --- | --- |
| Framework | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| Sprache | TypeScript `^5.9.0` (strict) |
| Styling | Einfaches CSS mit Keyframe-Animationen (`app/globals.css`) |
| Browser-APIs | Vibration API, Clipboard API |
| Hosting | Vercel |

## Repository-Struktur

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
