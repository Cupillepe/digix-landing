# DIGIX Group – Landing page

Landing page de **DIGIX Group** (Apps, Web, Automatización, Domótica y Cámaras), hecha con Next.js 15 + React 19 y exportada como sitio estático.

## Desarrollo local

```bash
npm install
npm run dev      # http://localhost:3000
```

## Build de producción

```bash
npm run build    # genera la carpeta out/ (HTML, CSS y JS estáticos)
```

## Configuración

- Número de WhatsApp, Instagram y enlaces: `lib/site.ts`
- Textos y secciones: `app/page.tsx`
- Estilos y colores: `app/globals.css` (variables en `:root`)

## Docker

```bash
docker compose up -d --build   # http://localhost:8080
```

O sin compose:

```bash
docker build -t digix-landing .
docker run -d -p 8080:80 --name digix-landing --restart unless-stopped digix-landing
```

La imagen compila la página con Node 20 y la sirve con Nginx (≈75 MB). Sirve para cualquier VPS o servidor con Docker.

## Publicar en Vercel (recomendado, gratis)

1. Crea una cuenta en https://vercel.com con tu GitHub.
2. Pulsa **Add New → Project** e importa este repositorio.
3. Deja la configuración por defecto (Next.js se detecta solo) y pulsa **Deploy**.
4. Obtendrás una URL tipo `digix-landing.vercel.app`. Cada `git push` vuelve a publicar la página automáticamente.
5. Dominio propio (opcional): en **Settings → Domains** agrega `digixgroup.com` y configura los DNS que indica Vercel en tu proveedor de dominio.

Como el sitio es estático (`output: "export"`), también se puede subir la carpeta `out/` a Netlify, Cloudflare Pages o cualquier hosting.

## Dominio propio (GitHub Pages)

1. Compra el dominio (Namecheap, Cloudflare, Porkbun…).
2. En el DNS del proveedor crea:
   - `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` `www` → `cupillepe.github.io`
3. En el repositorio: *Settings → Secrets and variables → Actions → Variables* crea `CUSTOM_DOMAIN` con el dominio (ej. `www.digix.group`).
4. En *Settings → Pages → Custom domain* escribe el mismo dominio y activa *Enforce HTTPS*.
5. Vuelve a ejecutar el workflow "Publicar en GitHub Pages".
