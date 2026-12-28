# Brief técnico: sitio corporativo estático (mismo stack, otro contenido)

Usá este documento como especificación para armar un **sitio web corporativo estático** con el mismo stack y las mismas convenciones de un proyecto de referencia. El contenido, la marca, las páginas y el copy son **nuevos**: no copies textos, logos, colores, URLs ni nombres de otro sitio.

Prioridades, en este orden: **rendimiento (Core Web Vitals)**, **SEO**, **accesibilidad**, **mantenibilidad**.

Si algo se puede resolver con HTML/CSS, no introduzcas JavaScript.

Versiones de referencia: diciembre 2026. Antes de pinear, confirmá en npm que no haya un major más nuevo.

---

## 1. Qué hay que construir

Un sitio institucional, sin CMS y sin backend propio.

Características típicas (adaptá según el brief de contenido que te pasen):

- Home
- Una o más páginas de oferta / servicios / productos
- Página institucional (nosotros / about)
- Página de contacto con formulario
- Header + footer compartidos
- Opcional: selector de idioma, modo claro/oscuro, descarga de PDF, etc.

El sitio se genera como HTML/CSS/JS pre-renderizado (`dist/`) y se puede hostear:

- En Vercel como deploy estático (sin adapter SSR)
- En cualquier servidor de archivos estáticos (nginx, Caddy, etc.)

No agregues `@astrojs/vercel` ni pases a SSR/edge functions salvo que se pida explícitamente.

**Runtime:** Node.js ≥ 22.23.4. Usá una LTS par (22, 24 o 26). Las versiones impares (23, 25) no están soportadas. Dejá un `.nvmrc` con la versión usada.

---

## 2. Stack obligatorio

| Pieza | Elección | Notas |
|---|---|---|
| Framework | **Astro 7** | `output: 'static'` en `astro.config.mjs`. Node ≥ 22.23.4. |
| Lenguaje | **TypeScript 6** | `strict: true` (`astro/tsconfigs/strict`). Nada de `.js` sueltos ni `.jsx`. Evitá `any`. |
| Estilos | **Tailwind CSS v4** | Plugin `@tailwindcss/vite`. Tokens en `src/styles/global.css` con `@theme`. |
| Islands | **Preact 11** | Runtime chico para menú, tema, formulario. React solo si una librería lo exige. |
| Fuentes | **Astro Fonts API** | Self-host en el build. Nada de `<link>` a `fonts.googleapis.com`. |
| SEO | `@astrojs/sitemap` | `sitemap.xml` + `robots.txt` |
| Typecheck | `@astrojs/check` | `astro check` (peers: TypeScript 5 o 6) |
| Seguridad | `security.csp` | CSP estable desde Astro 6; hashes de scripts/estilos procesados |
| Imágenes | `astro:assets` (`<Image />`) | Evitá `<img>` con rutas de `public/` salvo casos puntuales (favicon, logo SVG estático, etc.) |

TypeScript 7 existe, pero `astro check` todavía no lo soporta. No lo uses en este stack hasta que Astro lo documente como camino por defecto. La alternativa experimental es `@astrojs/ts-content-mapper` + `tsc --runExternalCode`.

### Dependencias de referencia

```json
{
  "type": "module",
  "engines": {
    "node": ">=22.23.4"
  },
  "scripts": {
    "dev": "astro dev",
    "check": "astro check",
    "build": "astro check && astro build",
    "preview": "astro preview",
    "astro": "astro"
  },
  "dependencies": {
    "@astrojs/preact": "^6.1.7",
    "@astrojs/sitemap": "^3.7.8",
    "@tailwindcss/vite": "^4.3.5",
    "astro": "^7.5.3",
    "preact": "^11.3.0",
    "tailwindcss": "^4.3.5",
    "typescript": "^6.0.3"
  },
  "devDependencies": {
    "@astrojs/check": "^0.9.12"
  }
}
```

No instales React, Svelte ni `@astrojs/tailwind` (este último está deprecado). No mezcles frameworks de UI.

No agregues librerías pesadas (icon packs completos, animation libraries) para resolver algo que se puede hacer con SVG inline o CSS.

---

## 3. Estructura de carpetas

```
src/
  components/         # Componentes .astro reutilizables (Header, Footer, Card…)
  components/preact/  # Islands Preact (.tsx) — solo si hacen falta
  components/pages/   # Bloques de contenido por página (HomeContent, AboutContent…)
  layouts/            # Layout.astro (head, header, main, footer)
  pages/              # Rutas (una página = un archivo)
  pages/en/           # Si hay i18n: rutas del idioma secundario
  i18n/               # config, paths, dictionaries
  lib/                # Helpers (theme, etc.)
  styles/             # global.css (Tailwind + tokens + CSS puntual)
  assets/             # Imágenes/íconos que pasan por el pipeline de Astro
  content/            # Content Collections, solo si hay contenido estructurado
public/               # favicon, robots.txt, PDFs, logos estáticos
```

### Convenciones de nombres

- Componentes `.astro` / `.tsx`: `PascalCase` (`HeroSection.astro`, `ContactForm.tsx`)
- Páginas en `src/pages`: `kebab-case.astro` (reflejan la URL)
- Nombres descriptivos. Evitá `Component1.astro` o `Section.astro`.
- No uses `src/fetch.ts`: en Astro 7 es un archivo reservado del advanced routing.

### Alias

En `tsconfig.json`:

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"],
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "preact",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

---

## 4. Configuración de Astro

Plantilla de `astro.config.mjs` (reemplazá `site`, locales, fuentes e integraciones según el brief):

```js
// @ts-check
import { defineConfig, fontProviders } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';
import sitemap from '@astrojs/sitemap';
import preact from '@astrojs/preact';

export default defineConfig({
  output: 'static',
  site: 'https://ejemplo.com',

  i18n: {
    defaultLocale: 'es',
    locales: ['es', 'en'],
    routing: {
      prefixDefaultLocale: false,
    },
  },

  fonts: [
    {
      provider: fontProviders.google(),
      name: 'Nombre Display',
      cssVariable: '--font-display-face',
      weights: [500, 600, 700],
      styles: ['normal'],
      subsets: ['latin'],
      fallbacks: ['ui-sans-serif', 'system-ui', 'sans-serif'],
    },
    {
      provider: fontProviders.google(),
      name: 'Nombre Body',
      cssVariable: '--font-body-face',
      weights: [400, 500, 600],
      styles: ['normal', 'italic'],
      subsets: ['latin'],
      fallbacks: ['ui-sans-serif', 'system-ui', 'sans-serif'],
    },
  ],

  security: {
    csp: {
      directives: [
        "default-src 'self'",
        "img-src 'self' data:",
        "font-src 'self'",
        "connect-src 'self' https://api.web3forms.com",
        "form-action 'self'",
        "base-uri 'self'",
        "object-src 'none'",
      ],
    },
  },

  integrations: [
    sitemap({
      i18n: {
        defaultLocale: 'es',
        locales: {
          es: 'es-AR',
          en: 'en',
        },
      },
    }),
    preact(),
  ],

  vite: {
    plugins: [tailwindcss()],
  },
});
```

Si el sitio es de un solo idioma, omití `i18n` y las carpetas/rutas del segundo idioma.

Si no hay formulario, sacá el host de Web3Forms de `connect-src`.

Astro 7 comprime HTML con reglas JSX: un salto de línea entre dos elementos inline puede comerse el espacio. Si hace falta, escribí `{" "}`.

El compilador de Astro 7 es estricto: cerrá todas las etiquetas y no metas bloques (`<div>`) dentro de `<p>`.

La CSP **no corre en `astro dev`**. Probala con `npm run build && npm run preview`.

Los `<script is:inline>` no se hashean solos. Si el tema necesita un script bloqueante en el `<head>`, hashealo con `Astro.csp?.insertScriptHash(...)`.

---

## 5. Arquitectura de páginas (patrón clave)

Las páginas en `src/pages` son **delgadas**. Solo:

1. Fijan el locale
2. Leen el diccionario
3. Pasan `title` y `description` al Layout
4. Renderizan un componente de contenido

Ejemplo:

```astro
---
import Layout from '../layouts/Layout.astro';
import HomeContent from '../components/pages/HomeContent.astro';
import { getDictionary } from '../i18n/dictionaries';

const locale = 'es' as const;
const dict = getDictionary(locale);
---

<Layout locale={locale} title={dict.home.metaTitle} description={dict.home.metaDescription}>
  <HomeContent locale={locale} />
</Layout>
```

El markup real vive en `src/components/pages/*Content.astro`. Así, si hay dos idiomas, ambas rutas reutilizan el mismo componente de contenido.

Si hay varias páginas de oferta con la misma estructura, usá **un** componente compartido (`OfferContent.astro`) y una página por slug, en lugar de duplicar markup.

---

## 6. Internacionalización (si aplica)

Patrón recomendado si el brief pide más de un idioma:

- Idioma por defecto en la raíz (`/`, `/nosotros`, `/contacto`)
- Idioma secundario bajo prefijo (`/en/`, `/en/about`, `/en/contact`)
- Slugs traducidos para páginas institucionales
- Copy y meta **centralizados** en `src/i18n/dictionaries.ts` (un objeto tipado por locale)
- Helpers en `src/i18n/config.ts` y `src/i18n/paths.ts`:
  - `getDictionary(locale)`
  - `getLocalizedPath(locale, pageKey)`
  - `switchLocalePath(currentPath, targetLocale)`
  - `getAlternateLinks(currentPath)` para `hreflang`

El Layout debe emitir:

- `<html lang={locale}>`
- `link rel="canonical"`
- `link rel="alternate" hreflang="…"` por locale
- `hreflang="x-default"` apuntando al idioma por defecto
- Open Graph `og:locale` según idioma

El selector de idioma es un `<a>` al path equivalente en el otro locale, no un island, salvo que haga falta estado.

---

## 7. Layout base

`src/layouts/Layout.astro` concentra el `<head>` y el chrome del sitio.

Props mínimas:

```ts
interface Props {
  locale: Locale; // o string si hay un solo idioma
  title: string;
  description: string;
  ogImage?: string;
}
```

El `<head>` debe incluir:

- `charset`, `viewport`, `title`, `meta description`, `canonical`
- Open Graph: `og:type`, `og:site_name`, `og:locale`, `og:title`, `og:description`, `og:url`, `og:image`
- Twitter Card: `summary_large_image` + title/description/image
- Favicons (`favicon.ico`, 16/32, `apple-touch-icon`)
- Fuentes con `<Font />` de `astro:assets` (preload solo del peso visible above the fold)
- Si hay tema oscuro: un script bloqueante que aplique la clase `dark` **antes del paint**, leyendo `localStorage` y `prefers-color-scheme`, para evitar flash. Si es `is:inline`, registrá su hash en la CSP.

El `<body>`:

- Skip link al `#main` (`sr-only` + visible al foco)
- `<Header />`
- `<main id="main">` con `<slot />`
- `<Footer />`

Cada página define `title` y `description` únicos vía props del Layout. No hardcodees el mismo meta en todas las páginas.

---

## 8. Estilos: Tailwind CSS v4

**No uses `tailwind.config.mjs`.** En Tailwind v4 los tokens viven en `src/styles/global.css`.

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));

@theme {
  --color-brand-ink: #…;
  --color-brand-navy: #…;
  --color-brand-teal: #…;
  --color-surface: #ffffff;
  --color-surface-muted: #…;
  --color-ink: #…;
  --color-ink-muted: #…;
  --color-danger: #…;
  --color-on-inverse: #…;

  /* Las familias las inyecta la Fonts API */
  --font-display: var(--font-display-face);
  --font-body: var(--font-body-face);
}
```

Reglas:

- Mobile-first: estilo base = mobile; después `sm:`, `md:`, `lg:`
- Colores y fuentes salen del sistema de diseño (tokens), no de valores arbitrarios repetidos (`bg-[#1a1a1a]`)
- Si un valor arbitrario se usa más de una vez, se convierte en token
- CSS plano solo para casos puntuales (keyframes complejos) y siempre en `global.css`
- No uses `@apply` para reemplazar clases enteras de componentes
- `:focus-visible` con outline visible
- Respetá `prefers-reduced-motion` (desactivar animaciones y `scroll-behavior: smooth`)

Si hay modo oscuro:

- Clase `dark` en `<html>`
- Redefiní tokens de superficie/tinta/marca en `html.dark { … }`
- Persistí la preferencia en `localStorage` con una key propia del proyecto
- El toggle es un island Preact con `client:load`

---

## 9. Islands: cuándo y cómo hidratar

Por defecto un componente Astro **no se hidrata** (cero JS al cliente). Eso es lo deseado para ~90% del sitio.

Usá Preact **solo** cuando el componente necesita estado o interacción real:

- Menú móvil
- Toggle de tema
- Formulario con validación
- Tabs, acordeones, carrusel

Si la interacción es mínima, un `<script>` de Astro alcanza y evita el runtime.

Directivas, de más restrictiva a menos:

| Directiva | Cuándo |
|---|---|
| `client:visible` | Interactivo debajo del fold (formulario de contacto) |
| `client:idle` | Interactividad no crítica |
| `client:load` | Tiene que estar lista al pintar (menú, toggle de tema) |
| `client:only` | Evitar, salvo que el componente no se pueda renderizar en servidor |

En Preact:

- Importá hooks desde `preact/hooks`
- Preferí `class` antes que `className`
- En inputs controlados, `onInput` es más fiable que `onChange`
- Tipá las props con interfaces exportadas

---

## 10. Formulario de contacto (si aplica)

Patrón del proyecto de referencia:

- Island Preact `ContactForm.tsx` hidratado con `client:visible`
- Validación en cliente (campos requeridos, email)
- Envío a un servicio externo de formularios estáticos (p. ej. [Web3Forms](https://web3forms.com/) → `https://api.web3forms.com/submit`)
- Access key en `PUBLIC_WEB3FORMS_ACCESS_KEY` (pública por diseño; restringir dominio en el dashboard)
- `.env.example` documentando la variable; `.env` no se commitea
- Honeypot anti-spam; si el plan lo permite, sumá captcha (hCaptcha / Turnstile)
- Labels, errores y estados (`sending` / `success` / `error`) vienen del diccionario i18n
- Accesibilidad: `<label htmlFor>`, `aria-invalid`, `aria-describedby`, mensajes con `role="alert"` / `role="status"`
- La CSP tiene que permitir `connect-src` al endpoint del formulario

Declará la env en `src/env.d.ts`:

```ts
/// <reference types="astro/client" />

interface ImportMetaEnv {
  readonly PUBLIC_WEB3FORMS_ACCESS_KEY?: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Si el brief no pide formulario, no lo agregues.

---

## 11. Accesibilidad (no negociable)

- HTML semántico: `<nav>`, `<main>`, `<header>`, `<footer>`, `<button>` (nunca `<div onClick>`)
- Imágenes con `alt` descriptivo, o `alt=""` si son decorativas
- Foco visible en todo lo interactivo
- Contraste AA mínimo en texto sobre fondo
- `prefers-reduced-motion` en cualquier animación
- Menú móvil: `aria-expanded`, `aria-controls`, `role="dialog"`, `aria-modal`, cierre con Escape, foco al abrir
- Skip link al contenido principal

---

## 12. Rendimiento y SEO

- `output: 'static'`
- Cero JS salvo islands necesarios
- Imágenes vía `astro:assets` cuando corresponda
- Fuentes self-hosted con la Fonts API (preload mínimo)
- `<title>` y `meta description` únicos por página
- `@astrojs/sitemap` + `public/robots.txt` apuntando al sitemap
- Open Graph / Twitter Card en el Layout
- SVG inline para íconos
- CSP con hashes, sin `'unsafe-inline'`

`public/robots.txt` de ejemplo:

```
User-agent: *
Allow: /

Sitemap: https://ejemplo.com/sitemap-index.xml
```

---

## 13. Diseño visual

El sitio tiene que tener **identidad propia**, no parecer un template genérico.

Antes de generar hero, secciones o cards, definí un sistema concreto para **esta** marca:

- Paleta de 4–6 colores nombrados en hex
- Tipografía: una fuente display + una de texto
- Un layout concept propio

Todo color y tamaño de fuente sale de ese sistema (`@theme` en `global.css`).

### Evitá defaults típicos de diseño generado por IA

Salvo que el brief pida explícitamente uno de estos looks, no caigas por default en:

- Fondo crema (~`#F4F1EA`) + serif de alto contraste + acento terracota (~`#D97757`)
- Fondo casi negro + un único acento verde ácido o vermillion
- Layout tipo “broadsheet”: líneas finas, cero border-radius, columnas densas tipo diario

### Principios

- **Un elemento con personalidad, el resto disciplinado.** Elegí una firma (hero, patrón gráfico, transición) y mantené el resto sobrio.
- **La tipografía comunica marca.** Escala clara, usada igual en todo el sitio.
- **La estructura debe significar algo.** Numeración 01/02/03 o timelines solo si el contenido es realmente una secuencia.
- **Motion con propósito.** Poco y coherente. Ante la duda, menos animación.
- **Copy como material de diseño.** Textos específicos de la empresa. Voz activa. Nada de lorem ipsum ni frases vacías tipo “Soluciones innovadoras para tu negocio”.

### Checklist visual

- ¿Funciona en mobile (375px) sin scroll horizontal ni texto cortado?
- ¿El foco de teclado es visible y sigue un orden lógico?
- ¿Colores y tipografías salen de los tokens?
- ¿Hay al menos una decisión de diseño específica de esta marca?

---

## 14. TypeScript

- `strict: true`
- TypeScript 6 + `astro check`
- `interface Props { ... }` explícita en cada `.astro` que reciba props
- Interfaces exportadas para props de Preact
- Nada de `any` salvo justificación en comentario

---

## 15. Git

- No commitear `node_modules`, `dist/`, `.astro/`, ni `.env`
- `.gitignore` típico:

```
.astro/
node_modules/
.env
.env.*
!.env.example
.DS_Store
*.log
```

- Commits en español o inglés, consistentes: `feat: …`, `fix: …`, `chore: …`

---

## 16. Qué tenés que inventar / pedir (contenido nuevo)

Este brief **no** incluye el contenido. Antes de codear, necesitás (o tenés que pedir):

1. Nombre de la marca, dominio (`site`) y tagline
2. Idiomas (uno o varios) y mapa de URLs
3. Lista de páginas y qué va en cada una
4. Copy real (o un brief suficiente para redactarlo)
5. Paleta, tipografías y assets (logo, favicon, fotos, PDFs)
6. Datos de contacto (email, teléfono, redes)
7. Si hay formulario: proveedor y access key
8. Si hay modo oscuro, i18n, descarga de PDF, etc.

No reutilices:

- Nombres, slugs, copy, logos o PDFs de otro proyecto
- La paleta, las fuentes o las animaciones de marca de otro sitio
- Access keys, emails o teléfonos de otro sitio
- El dominio en `site`, `robots.txt` o metadatos

---

## 17. Orden de trabajo sugerido

1. Scaffold Astro 7 + TypeScript 6 + Tailwind v4 + Preact + sitemap (Node ≥ 22.23.4)
2. Definir sistema de diseño (tokens, Fonts API, layout)
3. Layout + Header + Footer + CSP
4. i18n (si aplica): config, paths, dictionaries
5. Páginas delgadas + componentes de contenido
6. Islands solo donde haga falta
7. SEO: metas, OG, robots, sitemap, favicons
8. `astro check`, build estático y preview (la CSP se valida en preview, no en dev)
9. Revisar mobile, foco, contraste, reduced motion

Comandos:

```bash
nvm use
npm install
npm run dev
npm run build
npm run preview
```

La salida queda en `dist/`.

---

## 18. Criterio de terminado

El proyecto está listo cuando:

- `npm run build` genera un sitio estático sin errores de tipos ni de Astro
- Cada ruta tiene title y description propios
- Header, footer y navegación funcionan en mobile y desktop
- No hay JS de cliente salvo islands justificados
- Las fuentes se sirven desde el propio sitio
- En `preview`, la consola no muestra violaciones de CSP
- El HTML es semántico y el foco es visible
- Los tokens de diseño se usan de forma consistente
- El copy es específico de la nueva marca
- `dist/` se puede servir como archivos estáticos
