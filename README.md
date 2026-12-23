# Bryophyta, el bosque

Una nave de musgo, cemento y cromo en un bosque imaginado, inspirado en el sur de Chile. Se recorre en 360° desde el navegador: el techo, la terraza, las espinas, los helechos, el agua, el herbario y un monito del monte que duerme en el musgo.

Bryophyta es el nombre científico de los musgos.

## Controles

- Arrastra o usa las flechas para mirar.
- Usa la rueda del mouse para acercarte.
- Toca un círculo para ir a otro lugar.

## Cómo está hecho

Cada lugar es una imagen de 360° renderizada en Blender (Cycles), con su mapa de distancias. Three.js la convierte en un espacio con profundidad, por eso la cámara puede moverse y viajar de un lugar a otro.

- `index.html`: la página
- `js/visor.js`: el recorrido
- `datos/`: imágenes, distancias, sonido y textos (`puntos.json`)

Es un sitio estático: no hay que instalar ni compilar nada. Para verlo en tu computador necesitas un servidor local, por ejemplo `python -m http.server`.

Three.js se carga desde jsDelivr y las tipografías desde Google Fonts.
