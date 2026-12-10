# Galería de arte · Portfolio de Sera

HTML5 + CSS3 + JavaScript sin frameworks, para GitHub Pages. La publicación de obras es real: el panel `admin.html` habla con un backend ligero (Cloudflare Worker) que valida la sesión y confirma en GitHub la imagen (`assets/artworks/`) y el JSON (`data/artworks.json`) mediante la workflow `publish-artwork.yml`.

```
navegador (admin.html) ──login/sesión firmada──► Worker (secretos: GH_TOKEN, ADMIN_USER, ADMIN_PASSWORD, SESSION_SECRET)
                                                   ├─ PUT imagen  → GitHub Contents API (commit)
                                                   └─ dispatch    → GitHub Action → jq edita data/artworks.json → commit → Pages despliega
```
Ningún token ni contraseña está en el frontend.

## Puesta en marcha
1. **Repositorio**: sube todo el contenido de esta carpeta (rama `main`). En *Settings → Pages* elige *Deploy from a branch → main / (root)*.
2. **Actions**: *Settings → Actions → General → Workflow permissions → Read and write permissions*.
3. **Token**: *Settings (tu perfil) → Developer settings → Fine-grained tokens*: solo este repositorio; permisos *Contents: Read and write* y *Actions: Read and write*.
4. **Worker** (cuenta gratuita de Cloudflare):
   ```
   cd worker
   # edita wrangler.toml: REPO, BRANCH, ALLOWED_ORIGIN (https://TU-USUARIO.github.io)
   npx wrangler login
   npx wrangler secret put GH_TOKEN        # el token del paso 3
   npx wrangler secret put ADMIN_USER
   npx wrangler secret put ADMIN_PASSWORD  # contraseña larga
   npx wrangler secret put SESSION_SECRET  # cadena aleatoria larga (p. ej. openssl rand -hex 32)
   npx wrangler deploy
   ```
   Si el repositorio ya está conectado a **Workers Builds** en Cloudflare, los cambios en la rama configurada se despliegan automáticamente en cada push; no hace falta instalar Node.js en el ordenador para el trabajo diario.
5. En `js/config.js` pon la URL del Worker en `api`, y tu correo, Instagram y nombre. Haz commit y push.
6. Entra en `https://TU-USUARIO.github.io/REPO/admin.html`, inicia sesión y gestiona la galería. La guía para la administración está disponible en `manual.html`. Los cambios de obras tardan normalmente 1–2 minutos en aparecer (Action + Pages); el panel lo detecta solo.

## Personalización
- Textos y traducciones: `js/translations.js`. Datos de contacto, fotos y URL del backend: `js/config.js`.
- Sustituye `assets/images/hero.svg` y `portrait.svg` por tus imágenes (actualiza las rutas en `config.js`).
- Borra las obras de demostración desde el panel cuando quieras.
- Si el despliegue de Pages no se lanza tras un commit del bot, usa *Pages → Source: GitHub Actions* o un token personal en lugar de `GITHUB_TOKEN`.

## Seguridad y límites
- Sesión firmada (HMAC) de 2 h; el Worker retrasa los intentos de login fallidos. Añade una regla de *Rate limiting* en Cloudflare para endurecerlo.
- Las imágenes se convierten a WebP (máx. 2000 px) en el navegador antes de subirse.
- El panel no aparece en el menú ni se indexa (`noindex`), pero su protección real es el login del Worker.

## Ampliación: colecciones, proceso creativo e inspiración
- **Datos**: `data/collections.json`, `creative-process.json`, `inspiration.json` (ids únicos; las colecciones referencian ids de obras, una obra puede estar en varias; los procesos referencian una obra con `artwork`). Imágenes en `assets/collections|creative-process|inspiration/`.
- **Panel** (`admin.html`): pestañas Obras · Colecciones · Proceso creativo · Inspiración. Permite editar y eliminar obras, sustituir o retirar sus imágenes y gestionar colecciones, etapas e inspiración. El Worker expone `GET/PUT /data/<nombre>` y `POST /upload`, y confirma los cambios en GitHub con la Contents API. **Vuelve a desplegar el Worker** (`npx wrangler deploy`) tras actualizar `worker/worker.js`.
- **Vista previa**: las publicaciones en borrador (`published:false`) no se muestran al público; el botón *Vista previa* abre la página con `#preview`, que las incluye. Ojo: en un repositorio público el JSON de borradores es legible.
- **Galería**: puertas → vestíbulo de exposiciones → exposición (`gallery.html#c=<id>`). Obra concreta: `gallery.html#w=<id>`.
- Al eliminar una obra, las colecciones que la citan simplemente dejan de mostrarla; al guardar la colección desaparece su referencia.

## Guía para administrar la galería
La página `manual.html` se enlaza únicamente desde el botón del panel de administración; no aparece en el pie público de la web. Explica cómo iniciar sesión, añadir/editar/eliminar obras, gestionar colecciones, proceso creativo e inspiración, usar borradores y entender los estados de publicación. La portada muestra únicamente la imagen principal y el carrusel de obras recientes; las tarjetas visuales usan marcos de madera y la galería abre con dos portones.
