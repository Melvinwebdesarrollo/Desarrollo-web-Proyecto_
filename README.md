# Desarrollo-web-Proyecto_
Melvin Mendoza , Kevin Vasquez, Gabriel García
# Zoológico FIEC — Proyecto final

Sitio web educativo sobre la fauna y la conservación en Panamá. Proyecto de **Desarrollo de Aplicaciones Web** (Universidad de Panamá, Facultad de Informática, Electrónica y Comunicaciones). Simula el encargo de un cliente ficticio. 

**Creadores:** Kevin Vasquez, Melvin Mendoza y Gabriel Garcia.

## Estructura

```text
Zoologico_FIEC/
├── index.html · nosotros.html · especies.html
├── experiencias.html · galeria.html · contacto.html
├── confirmacion.html          (resumen local del formulario)
├── assets/
│   ├── css/styles.css
│   ├── js/main.js
│   └── img/                   (imágenes locales; ver LEEME_IMAGENES.md)
├── presentacion/              (PPTX de 8 láminas y guion oral)
└── README.md
```

## Páginas

| Página | Contenido |
|---|---|
| Inicio | Portada, cifras, especies destacadas, por qué importa, tarifas, horarios y calculadora |
| Nosotros | Historia, misión, visión, objetivos, metodología y equipo |
| Especies | 7 fichas con buscador (sin distinguir tildes) y filtros por grupo |
| Experiencias | 6 actividades educativas y normas de respeto |
| Galería | 16 imágenes con filtros y vista ampliada (`<dialog>`) |
| Contacto | Formulario validado, datos de referencia y preguntas frecuentes |
| Confirmación | Resumen imprimible de lo ingresado |

## Tecnologías

HTML5 semántico, CSS3 externo (variables, Grid, Flexbox, `clamp()`, media queries, estilos de impresión) y JavaScript sin frameworks. Tipografías: **Fraunces** (títulos) e **Inter** (textos). Paleta: verde bosque `#173b31`, verde musgo `#56745b`, dorado `#d9b76a` y crema `#f7f6f0`.

## Interacciones con JavaScript

Menú móvil · menú de descubrimiento · pestañas accesibles (flechas, Inicio, Fin) · búsqueda y filtros · fichas desplegables · calculadora de tarifas · galería con filtros y vista ampliada · validación del formulario con mensajes por campo y contador de caracteres · resumen imprimible · imágenes con respaldo en línea.

## Efectos visuales

Aparición progresiva al hacer scroll, contadores animados, tarjetas con elevación, zoom de imagen y foco de luz que sigue al puntero, barra de progreso de lectura, cabecera con sombra al desplazarse y botón «volver arriba». Todo se desactiva con `prefers-reduced-motion`.


## Publicar en GitHub Pages

1. Crea un repositorio y sube el contenido de `Zoologico_FIEC/` (con `index.html` en la raíz).
2. En **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`.
3. Copia la URL publicada y agrégala aquí: **URL del sitio: _pendiente_**.

## Formulario y privacidad

La validación ocurre en el navegador. Los datos se guardan temporalmente en `sessionStorage` solo para mostrar el resumen; **no se envían a ningún servidor, no se envían correos y no se procesan pagos.**

## Tarifas y horarios

Son valores ilustrativos de la demostración académica.

## Imágenes y atribuciones

Las fotografías provienen de [Wikimedia Commons](https://commons.wikimedia.org/) y [Unsplash](https://unsplash.com/). La lista de fuentes está en `assets/img/LEEME_IMAGENES.md`. Revisa autoría y licencia antes de redistribuirlas.

## Lista de pruebas manuales

- Recorrer las siete páginas y comprobar el menú (escritorio y móvil).
- Buscar «aguila» y verificar que encuentra «Águila harpía»; buscar algo inexistente y ver el aviso.
- Usar las pestañas de Nosotros con teclado.
- Filtrar y ampliar imágenes en la Galería.
- Enviar el formulario vacío, con datos inválidos y completo; imprimir el resumen.
- Cambiar tipo y cantidad en la calculadora.
