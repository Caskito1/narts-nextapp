# NARTS Foundation — Sitio web

Sitio web bilingüe (ES/EN) de **NARTS Foundation**, fundación cultural dedicada al arte, la cultura y la comunidad: landing institucional con proyectos, equipo, galería, prensa, socios y contacto.

> Trabajo freelance para cliente externo (desarrollo del sitio). Repo de portfolio; no incluye credenciales ni variables de entorno.

## Funcionalidades

- Interfaz bilingüe español/inglés con selector de idioma (inglés por defecto).
- Landing con video de portada y secciones: Quiénes somos (misión y objetivos), Equipo, Proyectos, Galería, Prensa, Socios y Contacto.
- Contenido de las secciones centralizado en `src/language/es.json` y `src/language/en.json`.
- Formulario de contacto con reCAPTCHA y envío de correo vía Resend (`/api/contact`).
- Página de mantenimiento (`/mantenimiento`) controlada por `NEXT_PUBLIC_MAINTENANCE_MODE`.
- Metadata y Open Graph del sitio oficial.

## Stack

- Next.js 15 (App Router) + React 19
- Tailwind CSS 4, Framer Motion, Headless UI, Swiper, lucide-react
- Resend + reCAPTCHA
- Vercel

## Estructura

```
src/
├── app/
│   ├── page.js            portada y metadata
│   ├── mantenimiento/     página de mantenimiento
│   ├── api/contact/       envío de contacto (Resend + reCAPTCHA)
│   └── components/        secciones, navbar, footer y formulario
├── context/               contexto de idioma
└── language/              textos ES/EN
public/                    imágenes, videos y logos
```

## Puesta en marcha

Requisitos: Node.js y npm.

```bash
npm install
npm run dev
```

Abrir `http://localhost:3000`.

### Variables de entorno

Crear `.env.local` (no se versiona) con los nombres:

```dotenv
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET_KEY=
RESEND_API_KEY=
EMAIL_TO=
NEXT_PUBLIC_MAINTENANCE_MODE=
```

## Demo

[Sitio oficial](https://www.nartsfoundation.org/)
