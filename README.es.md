<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# happyday 🎂 — Página interactiva de felicitación de cumpleaños para móvil

**Una tarjeta de cumpleaños interactiva pensada primero para el móvil (생일 축하 웹페이지 · 모바일 생일 초대장), hecha con Next.js, React y TypeScript.** Quien la recibe abre la invitación, toca la vela de un pastel de cumpleaños dibujado con CSS para apagarla, ve una animación de un repartidor y después el mensaje de cumpleaños y un código de regalo de KakaoTalk (카카오톡 선물코드) con un botón para copiarlo.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://happyday-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![CSS Animations](https://img.shields.io/badge/Animations-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](./app/globals.css)

![happyday demo](docs/demo.gif)

🔗 **Demo en vivo:** https://happyday-eta.vercel.app

## Funciones

- **Flujo de cumpleaños en cuatro escenas** — notificación inicial → pastel → entrega → celebración, controlado por una sola fase de React `useState` (`intro` | `cake` | `delivery` | `celebrate`).
- **Vela que se apaga al tocarla** — el pastel, la vela, la llama, el resplandor y el humo están dibujados con CSS; al tocar la llama se reproduce la animación de apagado y humo.
- **Respuesta háptica** — una vibración corta de 35 ms mediante la Vibration API en los dispositivos que la admiten.
- **Animación de entrega** — una imagen de un repartidor (`public/delivery-rider.png`) cruza la pantalla con líneas de velocidad y, antes de la revelación, aparece "선물이 도착했어요 ✓".
- **Celebración con confeti** — 34 piezas de confeti animadas caen en la pantalla final.
- **Tarjeta del código de regalo** — muestra el nombre del regalo, el código, la fecha límite de registro y los pasos 카카오톡 선물함 → 선물코드 등록.
- **Copiar el código de regalo** — copia `GIFT_CODE` con la Clipboard API y muestra "복사했어 ✓" durante 1.8 s.
- **Enlace de canje** — **선물 등록하러 가기** abre `GIFT_URL` en una pestaña nueva.
- **Repetir** — **촛불 다시 켜기** vuelve a la escena del pastel.
- **Diseño móvil** — la página tiene un ancho máximo de 480 px, un diseño más compacto por debajo de 420 px y soporte para `prefers-reduced-motion`.
- **Sin backend** — no hay claves de API, base de datos ni lógica de servidor; se puede desplegar como una aplicación Next.js estática.

Esta es una página de felicitación personal, no un editor de invitaciones ni un servicio de envío de regalos.

## Flujo de escenas

```mermaid
flowchart LR
    A["1. Intro<br/>열어보기"] -->|tap| B["2. Cake<br/>tap the candle"]
    B -->|"blow out<br/>+ 35 ms vibration"| C["3. Delivery<br/>rider animation · 4.8 s"]
    C -->|auto| D["4. Celebration<br/>message + gift code"]
    D -->|"촛불 다시 켜기"| B
    D -->|"코드 복사"| E["Clipboard"]
    D -->|"선물 등록하러 가기"| F["GIFT_URL"]
```

| Escena | Qué ocurre |
| --- | --- |
| **1. Intro** | Una notificación de cumpleaños invita a quien la recibe a tocar **열어보기** |
| **2. Cake** | Aparece un pastel de cumpleaños dibujado con CSS; al tocar la vela se apaga la llama |
| **3. Delivery** | Una ilustración de un repartidor cruza la pantalla durante unos 4.8 segundos |
| **4. Celebration** | Aparecen el nombre de quien recibe, el mensaje de cumpleaños, el nombre del regalo, el código, la fecha límite y el enlace de registro |

## Inicio rápido

**Requisitos:** Node.js compatible con Next.js 16 y npm.

```bash
git clone https://github.com/homesweetlove/happyday.git
cd happyday
npm install
npm run dev
```

Abre `http://localhost:3000`. Para una compilación de producción:

```bash
npm run build
npm run start
```

## Personalizar la felicitación

Edita las constantes al inicio de [`app/page.tsx`](./app/page.tsx):

```ts
const RECIPIENT = "친구명";
const GIFT_CODE = "선물하기 코드";
const GIFT_NAME = "상품명";
const GIFT_EXPIRES = "카카오 선물하기 링크 유효기간";
const GIFT_URL = "카카오 선물하기 링크";
```

| Constante | Dónde se usa |
| --- | --- |
| `RECIPIENT` | Nombre en la felicitación final, `{RECIPIENT}, 생일 축하해! 🎉` |
| `GIFT_CODE` | Código de regalo que se muestra en la tarjeta y se copia con **코드 복사** |
| `GIFT_NAME` | Título del regalo en la tarjeta |
| `GIFT_EXPIRES` | Fecha límite de registro que se muestra como **등록 기한** |
| `GIFT_URL` | Destino de **선물 등록하러 가기**; usa una URL completa `https://` |

Para reescribir los deseos de cumpleaños, edita el texto de la sección `celebrate` de `app/page.tsx`. La imagen del repartidor es [`public/delivery-rider.png`](./public/delivery-rider.png), y los estilos y las animaciones están en [`app/globals.css`](./app/globals.css).

> **Nota:** Un README anterior describía una constante `GIFT_IMAGE` y el intercambio de una imagen de cupón. La página actual **no** usa `GIFT_IMAGE`; muestra un código de regalo y un enlace de registro. `public/gifticon-placeholder.svg` y `public/delivery-rider.svg` siguen en el repositorio, pero `app/page.tsx` solo renderiza `delivery-rider.png`.

## Desplegar con Vercel

1. Haz un fork o clona el repositorio y sustituye los valores de felicitación y de regalo de ejemplo.
2. Importa el repositorio de GitHub en Vercel y selecciona la rama `main`.
3. Usa el preajuste de framework **Next.js** y deja la configuración predeterminada de compilación y de salida.
4. Abre la URL desplegada en un teléfono y revisa el espaciado, las animaciones, el botón de copiar y el enlace de registro.

## Antes de compartir

- **Cualquiera que pueda cargar la página puede leer el código de regalo y el enlace.** Los valores de `app/page.tsx` se publican con el sitio desplegado aunque todavía no sean visibles.
- No confirmes un código de regalo canjeable en un repositorio público. Comparte una compilación personalizada por un canal privado.
- Comprueba que el enlace y la fecha límite sean correctos; la página no valida ni canjea un regalo.
- El botón de copiar necesita soporte y permiso de la Clipboard API, que normalmente está disponible en HTTPS o localhost.
- Los metadatos de la página establecen `robots: noindex, nofollow`, así que la felicitación desplegada no está pensada para que los motores de búsqueda la indexen.

## Stack tecnológico

| Área | Tecnología |
| --- | --- |
| Framework | Next.js `^16.0.0` (App Router) |
| UI | React `^19.0.0`, React DOM `^19.0.0` |
| Lenguaje | TypeScript `^5.9.0` (strict) |
| Estilos | CSS plano con animaciones de fotogramas clave (`app/globals.css`) |
| APIs del navegador | Vibration API, Clipboard API |
| Alojamiento | Vercel |

## Estructura del repositorio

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
