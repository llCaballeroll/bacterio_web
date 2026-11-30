# Bacter.io · sitio web

Sitio estático de **Bacter.io** (GitHub Pages): portada, política de privacidad, términos y soporte.
Inglés en la raíz (idioma principal) y español en `/es/`. Sin dependencias externas (ni CSS ni JS de terceros).
Mismo chasis que `stickbeat_web` (estilo apple.com, guía en `Plugins/diseno-web`), con la marca de Bacter.io.

- URL (cuando se publique): https://llcaballeroll.github.io/bacterio_web/
- Portada: `index.html` · Privacidad: `privacy.html` · Términos: `terms.html` · Soporte: `support.html`
  (y lo mismo en `es/`). `404.html` usa rutas absolutas `/bacterio_web/…` porque GitHub Pages la sirve en cualquier ruta.
- La app ya apunta a `https://llcaballeroll.github.io/bacterio_web/privacy.html` (`lib/services/links.dart`).
- `css/styles.css`: todo el diseño. Degradado de marca verde gelatina → cian (`#4BE38A → #2EC8F2`) solo en botones
  y cifras. Mosaico `.danger` (rojo) para la sección de jefes. Las capturas son horizontales: clase `.screen.land`.
  Criaturas flotantes con `.critters` (las Leyenda llevan `.legend`, halo dorado).
- `js/site.js`: botones de tienda y aparición suave. **Cuando el juego esté publicado, pega los enlaces de las
  tiendas en `URLS.ios` y `URLS.android`.** Mientras estén vacíos, los botones salen desactivados con
  «Coming soon…» / «Muy pronto…».
- **Correo de soporte pendiente:** aparece como `CORREO_PENDIENTE` en privacy, terms y support (EN y ES).
  Reemplazar en todos: `grep -rl CORREO_PENDIENTE . | xargs sed -i '' 's/CORREO_PENDIENTE/el@correo/g'`.
- `assets/img/`:
  - `icon-32/180/192/512.png`: salen del ícono de la app (`ios/Runner/Assets.xcassets/AppIcon.appiconset`).
  - `logo.webp`: `moviles/bacterio/assets/promo/logo_bacterio.png` a 920 px.
  - `cepas/*.webp`: las 36 cepas, 8 anticuerpos y 2 jefes de `assets/promo/` a 360 px (render procedural, transparentes).
  - `shots/<pantalla>-<ancho>.webp`: capturas del simulador iPhone 18 Pro Max (2868×1320) en `1400` y `760` px de ancho.
    Pantallas: `game`, `evolve`, `boss`, `shop`, `home`. Hoy están en español (el juego aún no está traducido);
    cuando tenga los 16 idiomas, hacer `en-…` y `es-…` como en Stickbeat.
  - `og-image.jpg` (1200×630) para compartir en redes.
- Las capturas se sacan con el simulador y `--dart-define` (ver `MEMORIA.md` del juego): `CEPA_NOADS=true`, y
  `CEPA_START=game CEPA_LEVEL=22 CEPA_AUTO=true` (partida), `CEPA_MAX=true` (jefe), `CEPA_LEVEL=8` (evolución),
  `CEPA_START=shop CEPA_TAB=0` (tienda).
- `robots.txt` y `sitemap.xml` con todas las páginas en inglés y español.
- `app-ads.txt` **no va aquí**: vive en la raíz `llcaballeroll.github.io` (misma cuenta de AdMob que las otras apps).
