# Cerebro para Windows

Web de descarga e instaladores de Cerebro. Cerebro guarda vídeos de YouTube y TikTok, libros y PDF en tu ordenador y encuentra cualquier frase al instante, sin internet y sin cuentas.

- Web: https://aitzolluengo.github.io/cerebro-web/
- Descarga: https://github.com/aitzolluengo/cerebro-web/releases/latest

Este repositorio solo sirve para distribuir la aplicación. No contiene su código fuente.

## Estructura

| Archivo | Qué es |
| --- | --- |
| `index.html` | La web completa, en un solo archivo y sin recursos externos |
| `LICENCIAS.txt` | Licencias del software de terceros que incluye el instalador |
| `apple-touch-icon.png`, `icon-512.png` | Iconos |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual |

GitHub Pages publica la raíz de la rama principal. El instalador no se guarda en el repositorio: se sube a Releases.

## Publicar una versión

1. Compilar `Cerebro-Setup.exe` y calcular su huella con `Get-FileHash .\Cerebro-Setup.exe -Algorithm SHA256`.
2. En `index.html`, sustituir `{{TAMANO_MB}}` y `{{SHA256}}`, que aparecen una vez cada uno. En versiones posteriores, cambiar también el número de versión (aparece dos veces) y la fecha.
3. Crear la Release y subir el archivo con el nombre exacto `Cerebro-Setup.exe`: el botón de descarga apunta siempre a la última.
4. Publicar los cambios de la web.
