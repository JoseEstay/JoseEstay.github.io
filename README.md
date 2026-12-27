# Portafolio de José Estay

Sitio personal en español e inglés: https://joseestay.github.io

HTML y CSS, sin dependencias ni paso de compilación. GitHub Pages lo publica desde la rama `main`.

## Verlo en local

```bash
python3 -m http.server 8000
```

Abre http://localhost:8000.

## Agregar un proyecto

1. Copia un bloque `<li class="capa ...">` en `index.html` y otro en `en/index.html`. El más reciente va arriba.
2. Elige la clase según la tecnología principal: `nest`, `aws`, `express`, `movil` o `java`. Esa clase define el color y la trama.
3. Para una tecnología nueva, agrega en `estilos.css` una clase con `--color`, `--paso` y `--trama`, y súmala a la leyenda de las dos páginas.

## Cambiar los estilos

Si editas `estilos.css`, sube el número de `estilos.css?v=3` en `index.html` y en `en/index.html`. Así los navegadores no mezclan la página nueva con estilos guardados.

## Estructura

```
index.html      Página en español
en/index.html   Página en inglés
estilos.css     Estilos de las dos páginas
img/            Capturas, ícono e imágenes para compartir
fuentes/        Sanchez y Encode Sans, con sus licencias (SIL OFL 1.1)
```
