# Appico — Evolving Labs

Sitio corporativo estático (Astro 7 + Tailwind CSS 4 + Preact). Español (raíz) e inglés (`/en/`).

Requiere Node.js ≥ 22.23.4 (ver `.nvmrc`).

## Desarrollo

```bash
nvm use
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

`npm run build` corre `astro check` y después `astro build`.

La salida queda en `dist/` (hosteable en Vercel estático o cualquier servidor de archivos).

## Contacto / Web3Forms

El formulario envía a [Web3Forms](https://web3forms.com/) (`https://api.web3forms.com/submit`).

La access key vive en `PUBLIC_WEB3FORMS_ACCESS_KEY` (ver `.env.example`). Es pública por diseño; en el dashboard de Web3Forms conviene restringir el dominio permitido.

## Idiomas

| ES | EN |
|----|----|
| `/` | `/en/` |
| `/nosotros` | `/en/about` |
| `/contacto` | `/en/contact` |
| `/synapse` … `/flow` | `/en/synapse` … `/en/flow` |

Copy y meta viven en `src/i18n/dictionaries.ts`.
