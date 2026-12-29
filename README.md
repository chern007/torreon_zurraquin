# Torreón Zurraquín — Visor 3D

Visor web interactivo del modelo fotogramétrico 3D del **Torreón Zurraquín** sobre mapas satélite y relieve 3D de **MapTiler** (`@maptiler/sdk` v5 + `@maptiler/3d` v5).

## Archivos
- `index.html`: visor interactivo con cambio de mapa base, relieve 3D y panel de **Ajustes** para afinar en vivo altitud, posición, giro, escala e iluminación.
- `torreon-zurraquin.glb`: copia centrada del modelo exportado desde Agisoft Metashape (`7,11 MB`, `199.999` triángulos, textura JPEG embebida, base apoyada en `Y = 0`).
- `.nojekyll`: evita el procesado Jekyll en GitHub Pages.

## Georreferencia inicial
Extraída directamente del proyecto de Agisoft Metashape:
- **Centro de la torre:** `40.74401775, -5.20173286` (WGS84, con corrección planimétrica `-1.2 m E, -2.4 m S` respecto al GPS bruto de Metashape `40.74403936, -5.20171864`)
- **Orientación:** `heading = 0°` (el modelo está exactamente en ENU: `+X` Este, `+Y` Arriba, `-Z` Norte)
- **Corrección vertical:** desplazado `-959.4788 m` en `Y` para dejar la base en `Y = 0` y colocarlo sobre el terreno (`AltitudeReference.GROUND`).

## Publicación en GitHub Pages
1. En el repositorio `https://github.com/chern007/torreon_zurraquin`, abre **Settings → Pages**.
2. En **Source**, selecciona **Deploy from a branch**, rama **`main`** y carpeta **`/ (root)`**.
3. Guarda y espera 1–2 minutos. El visor quedará disponible en:
   `https://chern007.github.io/torreon_zurraquin/`

> **Seguridad:** una vez publicado, conviene restringir tu API key de MapTiler en `cloud.maptiler.com` → **API keys** para que solo permita peticiones desde `https://chern007.github.io/*`.
