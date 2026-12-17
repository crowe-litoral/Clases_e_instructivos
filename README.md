# Curso de IA Crowe · Clases e instructivos

Sitio con las cuatro clases del curso de IA y la guía «De la idea a la iniciativa», protegido con contraseña.

## Cómo funciona

- `index.html` es la pantalla de entrada y las pestañas. Pide la contraseña una sola vez y la recuerda en ese navegador. «Salir» la olvida.
- `data/*.bin` son las clases y la guía, cifradas con AES-256-GCM. Sin la contraseña no se pueden leer, aunque el repositorio sea público.
- `data/config.json` guarda solo los datos públicos del cifrado (sal e iteraciones); no contiene la contraseña.
- Se pueden compartir enlaces directos a una pestaña: `#clase-1`, `#clase-2`, `#clase-3`, `#clase-4` y `#guia`.

## Publicar con GitHub Pages

1. En el repositorio, entrá a **Settings → Pages**.
2. En **Source**, elegí **Deploy from a branch**.
3. Elegí la rama **main** y la carpeta **/ (root)**, y guardá.
4. En uno o dos minutos el sitio queda en `https://crowe-litoral.github.io/Clases_e_instructivos/`.

## Cambiar la contraseña o actualizar una clase

Los archivos sin cifrar no están en este repositorio. Para cambiar la contraseña o subir una versión nueva de una clase, hay que volver a generar los archivos de `data/` y reemplazarlos. Quien tenga guardada la contraseña anterior va a tener que escribir la nueva.
