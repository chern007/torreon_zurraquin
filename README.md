# Torreón Zurraquín — Visor 3D

Visor web interactivo del modelo fotogramétrico 3D del **Torreón Zurraquín** sobre mapas satélite y relieve 3D de **MapTiler** (`@maptiler/sdk` v5 + `@maptiler/3d` v5).

## Archivos
- `index.html`: visor interactivo con cambio de mapa base (capas raster), relieve 3D opcional y panel de **Ajustes** para afinar en vivo altitud, posición (`N/S/E/O`), opacidad, giro, escala e iluminación.
- `torreon-zurraquin-high_quality.glb`: copia centrada del modelo en **alta calidad** (activo por defecto: `26,15 MB`, `806.661` triángulos, `420.543` vértices, textura JPEG de `9,32 MB`, base en `Y = 0`).
- `torreon-zurraquin.glb`: copia centrada del modelo en **baja calidad** (conservada como alternativa: `7,11 MB`, `199.999` triángulos, textura JPEG embebida, base en `Y = 0`).
- `.nojekyll`: evita el procesado Jekyll en GitHub Pages.

## Cambiar entre alta y baja calidad
En `index.html`, basta con comentar/descomentar la línea de `MODEL_URL`:
```js
const MODEL_URL = "./torreon-zurraquin-high_quality.glb"; // Alta calidad
// const MODEL_URL = "./torreon-zurraquin.glb";           // Baja calidad
```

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
