<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# happyday 🎂 — Page interactive de vœux d'anniversaire pour mobile

**Une carte d'anniversaire interactive pensée d'abord pour le mobile (생일 축하 웹페이지 · 모바일 생일 초대장), réalisée avec Next.js, React et TypeScript.** La personne destinataire ouvre une invitation, touche la bougie d'un gâteau d'anniversaire dessiné en CSS pour l'éteindre, regarde une animation de livreur, puis voit le message d'anniversaire et un code cadeau KakaoTalk (카카오톡 선물코드) avec un bouton de copie.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **Démo en direct :** https://happyday-eta.vercel.app

## Fonctionnalités

- **Parcours d'anniversaire en quatre scènes** — notification d'introduction → gâteau → livraison → célébration, piloté par une seule phase React `useState` (`intro` | `cake` | `delivery` | `celebrate`).
- **Bougie à éteindre d'un toucher** — le gâteau, la bougie, la flamme, la lueur et la fumée sont dessinés en CSS ; toucher la flamme lance l'animation d'extinction et de fumée.
- **Retour haptique** — une courte vibration de 35 ms via la Vibration API sur les appareils qui la prennent en charge.
- **Animation de livraison** — une image de livreur (`public/delivery-rider.png`) traverse l'écran avec des lignes de vitesse, puis "선물이 도착했어요 ✓" apparaît avant la révélation.
- **Célébration en confettis** — 34 confettis animés tombent sur l'écran final.
- **Carte du code cadeau** — affiche le nom du cadeau, le code cadeau, la date limite d'enregistrement et les étapes 카카오톡 선물함 → 선물코드 등록.
- **Copier le code cadeau** — copie `GIFT_CODE` avec la Clipboard API et affiche "복사했어 ✓" pendant 1.8 s.
- **Lien d'utilisation** — **선물 등록하러 가기** ouvre `GIFT_URL` dans un nouvel onglet.
- **Rejouer** — **촛불 다시 켜기** revient à la scène du gâteau.
- **Mise en page mobile** — la page est limitée à 480 px de large, avec une mise en page plus serrée sous 420 px et la prise en charge de `prefers-reduced-motion`.
- **Pas de backend** — pas de clés d'API, de base de données ni de logique serveur ; déployable comme application Next.js statique.

Il s'agit d'une page de vœux personnelle, pas d'un éditeur d'invitations ni d'un service de livraison de cadeaux.

## Enchaînement des scènes

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| Scène | Ce qui se passe |
| --- | --- |
| **1. Intro** | Une notification d'anniversaire invite la personne destinataire à toucher **열어보기** |
| **2. Cake** | Un gâteau d'anniversaire dessiné en CSS apparaît ; toucher la bougie éteint la flamme |
| **3. Delivery** | Une illustration de livreur traverse l'écran pendant environ 4.8 secondes |
| **4. Celebration** | Le nom de la personne destinataire, le message d'anniversaire, le nom du cadeau, le code cadeau, la date limite et le lien d'enregistrement apparaissent |

## Démarrage rapide

**Prérequis :** Node.js compatible avec Next.js 16, et npm.

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

Ouvrez `http://localhost:3000`. Pour une compilation de production :

```bash
npm run build
npm run start
```

## Personnaliser les vœux

Modifiez les constantes en haut de [`app/page.tsx`](./app/page.tsx) :

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| Constante | Où elle est utilisée |
| --- | --- |
| `RECIPIENT` | Nom dans les vœux finaux, `{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | Code cadeau affiché sur la carte et copié par **코드 복사** |
| `GIFT_NAME` | Titre du cadeau sur la carte cadeau |
| `GIFT_EXPIRES` | Date limite d'enregistrement affichée comme **등록 기한** |
| `GIFT_URL` | Cible de **선물 등록하러 가기** ; utilisez une URL complète `https://` |

Pour réécrire les vœux d'anniversaire, modifiez le texte de la section `celebrate` de `app/page.tsx`. L'image du livreur est [`public/delivery-rider.png`](./public/delivery-rider.png), et le style ainsi que les animations se trouvent dans [`app/globals.css`](./app/globals.css).

> **Remarque :** Un ancien README décrivait une constante `GIFT_IMAGE` et le remplacement d'une image de coupon. La page actuelle n'utilise **pas** `GIFT_IMAGE` ; elle affiche un code cadeau et un lien d'enregistrement. `public/gifticon-placeholder.svg` et `public/delivery-rider.svg` sont toujours dans le dépôt, mais `app/page.tsx` n'affiche que `delivery-rider.png`.

## Déployer avec Vercel

1. Forkez ou clonez le dépôt et remplacez les valeurs d'exemple des vœux et du cadeau.
2. Importez le dépôt GitHub dans Vercel et sélectionnez la branche `main`.
3. Utilisez le préréglage de framework **Next.js** et laissez les paramètres de compilation et de sortie par défaut.
4. Ouvrez l'URL déployée sur un téléphone et vérifiez l'espacement, les animations, le bouton de copie et le lien d'enregistrement.

## Avant de partager

- **Toute personne pouvant charger la page peut lire le code cadeau et le lien.** Les valeurs dans `app/page.tsx` sont livrées avec le site déployé même lorsqu'elles ne sont pas encore visibles.
- Ne validez pas un code cadeau utilisable dans un dépôt public. Partagez une version personnalisée par un canal privé.
- Vérifiez que le lien et la date limite sont corrects ; la page ne valide ni n'utilise un cadeau.
- Le bouton de copie nécessite la prise en charge et l'autorisation de la Clipboard API, normalement disponibles en HTTPS ou sur localhost.
- Les métadonnées de la page définissent `robots: noindex, nofollow`, donc les vœux déployés ne sont pas destinés à être indexés par les moteurs de recherche.

## Stack technique

| Domaine | Technologie |
| --- | --- |
| Framework | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| Langage | TypeScript `^5.9.0` (strict) |
| Style | CSS simple avec animations par images clés (`app/globals.css`) |
| API du navigateur | Vibration API, Clipboard API |
| Hébergement | Vercel |

## Structure du dépôt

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
