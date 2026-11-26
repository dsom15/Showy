# Curso 360° · Showy Barber Studio

Landing de inscripción al Curso 360°. Es una página estática: no necesita servidor, base de datos ni instalación.

## Archivos

```
index.html      → la página completa (estilos y código incluidos)
img/            → fotos de la página
.nojekyll       → evita que GitHub Pages procese el sitio con Jekyll
```

## Publicar en GitHub Pages

1. En GitHub: **New repository** → nombre, por ejemplo `showy-curso-360` → **Public** → **Create repository**.
2. **Add file → Upload files** → arrastra `index.html`, la carpeta `img` y `.nojekyll` → **Commit changes**.
3. **Settings → Pages** → en *Source* elige **Deploy from a branch** → rama `main`, carpeta `/ (root)` → **Save**.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/showy-curso-360/`.

`.nojekyll` empieza con punto y puede estar oculto en tu computador. En Mac se muestra con `Cmd + Shift + .`; en Windows, en el Explorador: **Vista → Mostrar → Elementos ocultos**. Si no lo subes, la página igual funciona.

### Dominio propio (opcional)

En **Settings → Pages → Custom domain** escribe el dominio (por ejemplo `curso.showybarber.com`) y crea en tu proveedor de dominio un registro **CNAME** que apunte a `TU-USUARIO.github.io`.

## Antes de pautar

### 1. Píxeles

En `index.html`, dentro de `<head>`, busca el comentario `PÍXELES` y pega ahí el código base de **Meta Pixel** y de **TikTok Pixel**. Los eventos ya están conectados:

| Evento | Cuándo se dispara |
| --- | --- |
| `Lead` (Meta) / `SubmitForm` (TikTok) | Envío válido del formulario (una sola vez) |
| `Contact` | Clic en cualquier botón de WhatsApp |
| `CTA_Click`, `WhatsApp_Click`, `Module_View`, `Form_Start`, `Scroll_50`, `Scroll_90` | Eventos personalizados de Meta y `window.dataLayer` (listos para GTM) |

### 2. Cupos y fecha (solo datos reales)

Busca `const CONFIG` al final de `index.html`:

```js
fechaInicio: '2026-12-14',               // AAAA-MM-DD
cierreInscripciones: '2026-12-10T20:00', // hora Colombia
cuposTotales: 8,
cuposRestantes: 3,
```

Si quedan vacíos, la página no muestra números. Cuando alguien abone, baja `cuposRestantes`, guarda y sube de nuevo el archivo (o edítalo directamente en GitHub con el lápiz ✎).

### 3. Fotos y videos reales

Sube los archivos a `img/` y pon su ruta en `CONFIG.media`:

```js
media: {
  heroVideo: 'img/hero.mp4',     // video de portada (opcional)
  practica: 'img/practica.jpg',  // panel «Practica»
  evoluciona: 'img/evoluciona.jpg',
  modulos: ['img/m1.jpg', 'img/m2.jpg', '', '', '', 'img/m6.mp4']
}
```

Acepta `.jpg`, `.png`, `.webp` y `.mp4`. Para reemplazar una foto existente, sube otra con el mismo nombre en `img/`.

> Las fotos del kit (`img/kit-*.jpg`) fueron generadas con IA como referencia. Reemplázalas por fotos del kit real antes de lanzar la pauta.

## Datos fijos

- WhatsApp: +57 322 884 2836 (constante `WA` en `index.html`).
- Inversión: $3.000.000 COP.
