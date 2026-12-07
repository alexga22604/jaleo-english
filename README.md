# JALEO ENGLISH

App (PWA) de la familia JALEO para repasar vocabulario de inglés del B2 con repetición espaciada.

- Abre al instante y funciona sin internet: la app queda guardada en el móvil (`sw.js`).
- Las palabras se guardan en el propio móvil (localStorage). Desde «Mis palabras» se puede exportar e importar una copia.
- Al añadir una palabra busca el significado en español (MyMemory) y un ejemplo (dictionaryapi.dev).

## Publicar en GitHub Pages
1. Sube estos archivos a la raíz de un repositorio público.
2. Settings → Pages → Source: «Deploy from a branch», rama `main`, carpeta `/ (root)`.
3. Abre `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/` en Safari → Compartir → «Añadir a pantalla de inicio».

Al cambiar algo, sube el número de `VERSION` en `sw.js` para que el móvil descargue la versión nueva.
