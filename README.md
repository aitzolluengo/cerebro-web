# Cerebro para Windows

Web de descarga e instaladores de Cerebro. Cerebro guarda vídeos de YouTube y TikTok, libros y PDF en tu ordenador y encuentra cualquier frase al instante, sin internet y sin cuentas.

- Web: https://aitzolluengo.github.io/cerebro-web/
- Descarga: https://github.com/aitzolluengo/cerebro-web/releases/latest

Este repositorio solo sirve para distribuir la aplicación. No contiene su código fuente.

## Estructura

| Archivo | Qué es |
| --- | --- |
| `index.html` | La web completa, en un solo archivo y sin recursos externos |
| `version.json` | Manifiesto que lee el avisador de actualizaciones de la app |
| `guia-cerebro.mp4`, `guia-poster.jpg` | Vídeo explicativo paso a paso (55 s) y su portada |
| `LICENCIAS.txt` | Licencias del software de terceros que incluye el instalador |
| `apple-touch-icon.png`, `icon-512.png` | Iconos |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual |

GitHub Pages publica la raíz de la rama principal. El instalador no se guarda en el repositorio: se sube a Releases.

## Publicar una versión

1. Subir `VERSION_APP` y `NOTAS_VERSION` en `version_app.py` y compilar desde cero con `empaquetar.py` (genera `dist/Cerebro-Setup.exe` y `dist/version.json`).
2. Crear la Release `vX.Y.Z` y subir el archivo con el nombre exacto `Cerebro-Setup.exe` (siempre antes de publicar `version.json`).
3. En `cerebro-web`, copiar `dist/version.json` y actualizar en `index.html` la versión (dos veces), la fecha, el tamaño y el SHA-256.
4. Hacer commit y push de `cerebro-web` para que GitHub Pages publique la web y el manifiesto.
