# Web — Soluciones & Transportes PG

Sitio vitrina single-page para `solucionesytransportes.cl`.

- **Stack:** HTML/CSS/JS vanilla, autocontenido en `index.html`
- **Hosting:** Vercel (deploy automático en push)
- **Dominio:** `solucionesytransportes.cl` (NIC Chile)
- **Identidad:** sistema PG v2 — blanco + Manrope 800 + Fraunces italic + acento naranja cobre `#D9542B`
- **Fuente única de verdad de marca:** `../../marca/SISTEMA_DISENO_PG.md`

## Estructura

```
web/
├── index.html        # Sitio completo (HTML + CSS inline + JS)
├── vercel.json       # Config Vercel (headers de seguridad básicos)
├── .gitignore
└── README.md
```

## Editar el sitio

Todo está en `index.html`. Buscar:

- **Servicios:** sección `<section ... id="servicios">`
- **Flota:** sección `<section ... id="flota">`
- **Cotizador:** sección `<section ... id="cotizador">` + JS `enviarCotizacion()`
- **Paleta y tipografía:** bloque `:root { ... }` al inicio del `<style>`
- **WhatsApp en CTAs y botón flotante:** buscar `56956258523`

Después de editar, hacer commit y push — Vercel deploya automático.

## Deploy inicial (primera vez)

1. **Confirmar dominio comprado en NIC Chile** — `solucionesytransportes.cl`
2. **Crear repo GitHub** (desde la cuenta del dueño):
   - Nombre sugerido: `web-pg` o `solucionesytransportes`
   - Privado o público (sin diferencia funcional)
3. **Subir `index.html` + `vercel.json`** al repo (push inicial)
4. **En Vercel dashboard:** Add New Project → Import del repo → Deploy
5. **Conectar dominio** en Vercel: Settings → Domains → Add `solucionesytransportes.cl` y `www.solucionesytransportes.cl`
6. **Apuntar DNS en NIC Chile** según las instrucciones que da Vercel:
   - Registro `A` apuntando a IP de Vercel
   - Registro `CNAME` para `www` apuntando a Vercel
7. SSL automático (gratis, ~minutos en propagar)

## Mantenimiento

Cada cambio de la web se hace acá → commit → push → Vercel deploya solo en menos de 1 minuto.
