# MEG Credit — sitio web

Sitio de MEG Credit: reparación de crédito en español en Orlando, Florida.

## Stack

Vite + React + React Router. Desplegado en Vercel (`vercel.json`). Supabase para datos (`supabase/`) y funciones serverless en `api/`.

## Desarrollo

```bash
npm install
cp .env.example .env.local   # completar las variables
npm run dev
npm run build                # sincroniza el blog y genera los archivos SEO
```

## Estructura

- `src/`: páginas y componentes. `design-system.md` documenta el diseño.
- `scripts/`: `sync-blog.mjs` y generación de archivos SEO durante el build.
- `public/`: `robots.txt`, `sitemap.xml`, `llms.txt`.
