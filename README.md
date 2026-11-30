# Meowdeling Barranco

Página académica de la tesis de reconstrucción 3D urbana aplicada a un segmento de Barranco (UTEC, 2026). Incluye el resumen, la demostración, el manuscrito y la bibliografía completa. `assets/ReporteFinal.pdf` es una copia optimizada que conserva las 148 páginas, el texto y los enlaces del original.

Comparador de dos recorridos sincronizados: malla sin textura y modelo texturizado. Arrastra el separador sobre el video o usa los controles para ajustar el porcentaje, la diagonal y el lado de la textura. Espacio reproduce o pausa; ← y → retroceden y avanzan cinco segundos.

El visor es estático: `index.html` carga los MP4 de `videos/` mediante rutas relativas. No necesita Python ni un servidor propio en producción. Los originales se conservan en `originales/` y no se suben a GitHub. Las copias para web conservan la resolución de 1920 × 1080 y los 24 fps, con una tasa de bits menor.

El botón «Descargar ZIP» abre el archivo del proyecto en Google Drive. El ZIP no forma parte del repositorio: para que pueda descargarlo cualquier visitante, el archivo debe estar compartido con «Cualquier persona con el enlace».

## Probar localmente

Abre `index.html` en el navegador. Si este restringe el acceso a archivos locales, sirve la carpeta con `npx --yes http-server . -a 127.0.0.1 -p 8765` y abre `http://127.0.0.1:8765/`.

## Publicar en GitHub Pages

Desde esta carpeta, inicia sesión con `gh`. La autenticación web autoriza a `gh` a crear el repositorio y configurar Pages; la clave SSH existente se usa para `git push`.

```bash
gh auth login --hostname github.com --git-protocol ssh --web --skip-ssh-key
```

Luego ejecuta:

```bash
gh repo create visualizador-de-ebarranco --public --source=. --remote=origin --push &&
gh api --method POST 'repos/{owner}/{repo}/pages' \
  -f 'source[branch]=main' -f 'source[path]=/' --jq '.html_url'
```

El repositorio y los videos optimizados serán públicos. Pages puede tardar unos minutos. Para consultar la URL y el estado de la publicación:

```bash
gh api 'repos/{owner}/{repo}/pages' --jq '{url: .html_url, estado: .status}'
```

Si el repositorio y Pages ya están configurados, las siguientes actualizaciones solo requieren `git push origin main`.
