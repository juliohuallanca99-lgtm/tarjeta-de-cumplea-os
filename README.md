# Tarjeta de cumpleaños 3D

Tarjeta desplegable en 3D (un teatrito de juguete) donde se pueden dejar fotos, textos y dibujos.

## Archivos

- `index.html`: la página.
- `app.js`: todo el programa (3D, editor de notas, fotos).

## Cómo publicarla con GitHub Pages

1. Sube `index.html`, `app.js` y este `README.md` a la raíz del repositorio.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y pulsa **Save**.
4. En uno o dos minutos la tarjeta queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Cómo llenarla con tus fotos y tu mensaje

Fuera de Claude, cada nota se guarda **solo en el navegador de quien la escribe**. Para que todos vean tus fotos, hay que "congelarlas" dentro de la página:

1. Abre tu tarjeta publicada en GitHub Pages, en la computadora.
2. Pulsa **Abrir la tarjeta** y luego **Firmar la tarjeta**.
3. Agrega tus fotos con **Foto** y tu mensaje con **Escribir**. Acomódalos y pulsa **Volver a la tarjeta**.
4. Arriba a la derecha pulsa **⬇ Descargar con mis notas**. Se descarga `Tarjeta de cumpleanos.html`.
5. Renombra ese archivo a `index.html` y súbelo al repositorio, reemplazando el anterior.

Desde ese momento, cualquiera que abra el enlace verá tus fotos y tu mensaje.

> Guarda una copia del `index.html` original por si quieres empezar de nuevo.

## Límites

- Hasta 6 notas por persona (fotos, textos y dibujos cuentan juntos).
- Las fotos se comprimen solas para que quepan.

## Privacidad

En el plan gratuito, GitHub Pages necesita un repositorio **público**: cualquiera que encuentre el repositorio puede ver las fotos. Si prefieres que sea privado, conecta el repositorio a **Vercel**, que publica repositorios privados gratis.
