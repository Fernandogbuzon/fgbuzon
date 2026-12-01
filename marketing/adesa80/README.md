# ADESA80 en Instagram

Carrusel de cuatro imágenes verticales de 1080 × 1350 px para el perfil de Fernando. Selecciona los PNG en el orden indicado. El PDF reúne las mismas láminas e incluye enlaces al caso, a las inscripciones y a Instagram.

[1. Portada](carrusel.001.png) · [2. El marcador](carrusel.002.png) · [3. Las inscripciones](carrusel.003.png) · [4. Contacto](carrusel.004.png) · [PDF para enviar a un club](../../dist/assets/caso-adesa80.pdf)

## Biografía propuesta

```text
Webs y gestión para clubes y negocios de Sanlúcar.
He creado la web y la plataforma de ADESA80.
↓ Mira el proyecto y cuéntame tu idea.
```

Añade el enlace `https://fgbuzon.com/#adesa80` en el campo de enlaces del perfil, con el título «Mi trabajo para ADESA80». Desde la página también se puede hablar con Fernando por WhatsApp.

## Pie de publicación

«¿Cómo quedó mi equipo?» y «¿Dónde apunto a mi hija?» son dos preguntas que una familia puede resolver en la web que hice para ADESA80, en Sanlúcar.

En el carrusel te enseño una ficha de partido y dónde encontrar las inscripciones. Puedes ver el proyecto en el enlace de mi bio.

¿Llevas un club? Escríbeme «CLUB» por privado y cuéntame qué pregunta respondéis cada semana.

## Texto alternativo

1. Portada verde con el trazado de una pista de baloncesto. «¿Cómo quedó mi equipo?» da paso a dos preguntas que resuelve la web de ADESA80 desde el móvil.
2. Captura de la web del club. El Infantil Mixto B quedó 63 a 75. Su ficha muestra también el jueves 28 de mayo a las 19:30 y el Polideportivo Municipal.
3. La pregunta «¿Dónde apunto a mi hija?» aparece sobre una captura del menú móvil. Una flecha señala «Inscríbete», donde las familias pueden abrir la Escuela de Invierno y consultar las categorías y la cuota.
4. Fernando pregunta qué consulta se repite en tu club. Invita a escribir «CLUB» a @fgbuzon por Instagram y enlaza su proyecto para ADESA80.

## Fuentes y edición

Los dos recortes proceden de la captura móvil de la web pública de ADESA80 que figura en el proyecto, tomada el 12 de septiembre de 2026. El marcador corresponde a ese archivo histórico. La oferta de inscripciones se consulta en el directorio vigente del club. [Captura original](../../dist/assets/adesa80-mobile.webp) · [Registro de captura](../../assets/reference/adesa80-sources.json) · [Directorio de inscripciones](https://adesa80.com/inscripciones)

Edita el texto en [carrusel.md](carrusel.md) y el diseño en [tema.css](tema.css). El tema carga la misma fuente Geist que la web desde `../../dist/assets/`. Desde esta carpeta, con Node.js 22, npm y Chrome, Edge o Firefox instalados, genera las cuatro imágenes y el PDF. Los comandos usan la versión de Marp CLI con la que se exportó el carrusel. [Documentación de Marp CLI](https://github.com/marp-team/marp-cli)

```sh
npx --yes @marp-team/marp-cli@4.5.1 --no-config --html --theme-set ./tema.css --allow-local-files --images png ./carrusel.md
npx --yes @marp-team/marp-cli@4.5.1 --no-config --html --theme-set ./tema.css --allow-local-files --pdf --output ../../dist/assets/caso-adesa80.pdf ./carrusel.md
```
