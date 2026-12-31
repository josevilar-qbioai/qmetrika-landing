# qmetrika.xyz

Sitio de QMetrika Labs: líneas de investigación, preprints, herramientas glass-box y blog.
HTML estático, sin build ni dependencias.

## Publicación

GitHub Pages sirve la rama **`main`** en la raíz, con dominio propio **qmetrika.xyz** (fichero `CNAME`).
La rama `master` conserva la primera landing de julio de 2026 y no se publica; sigue siendo la rama
por defecto del repositorio en GitHub, así que quien entra por la página del repositorio ve la versión
vieja. Para cambiarlo: Settings → General → Default branch → `main`.

## Estructura

| Ruta | Contenido |
|------|-----------|
| `index.html` · `en.html` | Portada: líneas de investigación, preprints y herramientas (ES/EN) |
| `vision.html` · `vision-en.html` | Visión, aportación y los resultados negativos (ES/EN) |
| `blog/` | Notas de laboratorio y artículos, con su índice en ES/EN |
| `tools/` | Herramientas web: `ef-synonymous`, `energorna` (variante «instrumento») |
| `qmetrika_video_es.html` · `qmetrika_video_en.html` | Vídeo de presentación |
| `assets/` | Logotipos, favicon y figuras |
| `qmetrika.css` · `blog.css` · `styles.css` | Hojas de estilo; `DESIGN_SYSTEM.md` documenta los tokens |

## Al tocar cifras

Las AUC y las métricas del sitio salen de los estudios del monorepo, no de la memoria. Antes de
cambiar una, contrástala con `CLAUDE.md` y con el `output/` del estudio correspondiente, y distingue
siempre la cifra **publicada en el preprint** de la **reejecutada después**: varias difieren.
