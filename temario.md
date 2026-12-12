---
titulo: "Tabla de contenido"
curso: "Páginas web"
url: https://aaramirez.github.io/paginas-web/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/temario.html.

## Parte 1 · El contenido

Qué pasa entre escribir una dirección y ver la página, y cómo se escribe el HTML que dice qué es cada cosa.

### 01. Cómo llega una página a tu pantalla

Del URL al píxel: DNS, la petición, el HTML que llega y cómo el navegador lo convierte en una imagen.

- Qué es una página web: archivos de texto que viajan por la red
- El URL por partes
- DNS, la petición y la respuesta, en una línea cada uno (las redes por debajo están en «Cómo funciona un telco» y HTTP a fondo en Backend y APIs)
- HTML, CSS y JavaScript: contenido, presentación y comportamiento
- El navegador por dentro: el árbol del DOM, los estilos, la maquetación y el pintado
- Por qué una página tarda en cargar

**Laboratorios**

- Del URL al píxel, animado: escribe una dirección y sigue cada paso hasta que la página aparece
- Desarma un URL: cambia el protocolo, el dominio, la ruta y los parámetros y mira qué representa cada parte

**Prácticas**

- Pestaña Red (*Network*): recarga una página, ordena las peticiones por tiempo y encuentra el documento HTML, las hojas de estilo y las imágenes. Qué observar: cuántas peticiones hace y cuál tarda más
- Pestaña Rendimiento (*Performance*): graba la carga de una página y ubica la maquetación y el pintado en la línea de tiempo

**Lo que te llevas:** Separar contenido, presentación y comportamiento.

### 02. Tu primera página y las herramientas del navegador

Un archivo `index.html`, la estructura mínima de un documento y las herramientas de desarrollo del navegador.

- El editor de texto y la carpeta del proyecto
- Etiquetas, atributos y anidamiento
- La estructura mínima: `doctype`, `html`, `head` y `body`
- Títulos, párrafos, listas, enlaces e imágenes
- Rutas relativas entre archivos
- Las herramientas del desarrollador: Elementos, Consola y Red, el taller que se usa en todo el curso
- La página personal: el proyecto que crece en todo el curso

**Laboratorios**

- Editor en vivo: escribe HTML a la izquierda y mira la página a la derecha
- Etiqueta mal cerrada: rompe el anidamiento y mira cómo el navegador corrige el árbol a su manera

**Prácticas**

- Panel Elementos (*Elements*): inspecciona un titular de un sitio de noticias, cambia su texto y su color en vivo y recarga. Qué observar: los cambios se pierden porque solo existían en tu navegador
- Ver el código fuente frente a Elementos: compara el HTML que llegó con el árbol que armó el navegador en tu página con una etiqueta mal cerrada
- Consola (*Console*): lee los avisos de una imagen con la ruta equivocada y corrígela

**Lo que te llevas:** Escribir un poco, recargar y mirar.

### 03. HTML semántico

Cada etiqueta dice qué es su contenido: encabezados, secciones, navegación, artículos y por qué no todo es un `div`.

- Semántica: decir qué es, no cómo se ve
- La jerarquía de encabezados, de `h1` a `h6`
- Las regiones: `header`, `nav`, `main`, `article`, `section`, `aside` y `footer`
- Énfasis, citas, tablas de datos y figuras
- Quién lee la semántica: lectores de pantalla, buscadores y vistas de lectura
- `div` y `span`: cuándo sí

**Laboratorios**

- El mismo contenido con `div` y con etiquetas semánticas, leído en voz alta por un lector de pantalla simulado
- El esquema del documento: mueve los encabezados y mira cómo cambia el índice que ve un lector de pantalla

**Prácticas**

- Árbol de accesibilidad (*Accessibility*): en Elementos, mira el rol y el nombre que recibe cada región de la página personal. Qué observar: un `div` no tiene rol y un `nav` sí
- Busca en Elementos los encabezados de un sitio conocido y arma su esquema de `h1` a `h3`

**Lo que te llevas:** Elegir la etiqueta por lo que significa el contenido.

## Parte 2 · La presentación

CSS decide cómo se ve cada cosa. Primero las reglas del juego (cascada y caja), después el texto y el color, y al final la maquetación en cualquier pantalla.

### 04. CSS: cascada, especificidad y modelo de caja

Selectores, qué regla gana cuando dos chocan, la herencia y la caja que envuelve cada elemento.

- Una regla: selector, propiedad y valor
- Dónde va el CSS: en línea, en `style` o en un archivo aparte
- Selectores: de tipo, de clase, de id, de atributo, combinadores y pseudoclases
- La cascada: origen, especificidad y orden
- Herencia
- El modelo de caja: contenido, relleno, borde y margen, y `box-sizing`
- `display`: bloque, en línea y lo que viene después

**Laboratorios**

- Inspector de especificidad: escribe dos selectores y mira cuál gana y por qué
- La caja por dentro: arrastra el relleno, el borde y el margen y mira el tamaño final

**Prácticas**

- Panel Estilos (*Styles*): encuentra una regla tachada y explica qué regla le ganó y por qué
- Pestaña Calculado (*Computed*): mira el valor final de una propiedad heredada y desde qué regla viene
- El diagrama de caja de las herramientas: cambia el relleno y el margen con el ratón y mira el tamaño final

**Lo que te llevas:** Estilos con clases y especificidad baja, para que la cascada trabaje a tu favor.

### 05. Texto, color e imágenes

Tipografía, colores, variables de CSS, fondos e imágenes que pesan poco.

- Tipografía: familias, tamaño, interlineado y fuentes web
- Color: nombres, hexadecimal, `rgb`, `hsl` y `oklch`
- Variables de CSS (propiedades personalizadas) y un tema claro y oscuro
- Fondos, bordes redondeados y sombras
- Imágenes: formatos (JPEG, PNG, SVG, WebP, AVIF) y su peso
- Imágenes que se adaptan: `srcset`, `picture` y carga diferida

**Laboratorios**

- Paleta en vivo: cambia una variable de color y mira toda la página cambiar, en tema claro y oscuro
- Báscula de imágenes: la misma foto en cada formato y calidad, con su peso y cómo se ve

**Prácticas**

- Selector de color de las herramientas: cambia el color del texto y mira la relación de contraste que calcula
- Pestaña Red filtrada por imágenes: compara el peso de cada imagen de la página personal antes y después de pasarla a WebP
- Emula el tema oscuro con `prefers-color-scheme` desde la pestaña Renderizado (*Rendering*)

**Lo que te llevas:** Definir el diseño con variables en un solo lugar.

### 06. Maquetación con Flexbox y Grid

Ordenar cajas en una fila o columna con Flexbox y en una cuadrícula con Grid.

- Cómo se maquetaba antes: tablas y `float`
- Flexbox: el eje principal y el eje cruzado
- Alinear, distribuir y repartir el espacio con `flex`
- Grid: filas, columnas y huecos
- Áreas con nombre y `fr`
- `gap`, y cuándo usar Flexbox y cuándo Grid
- Posicionamiento: `relative`, `absolute`, `fixed` y `sticky`

**Laboratorios**

- Editor visual de Flexbox: cambia dirección, alineación y reparto y mira moverse las cajas
- Editor visual de Grid: dibuja las áreas de la página personal y mira el CSS que resulta

**Prácticas**

- Insignias `flex` y `grid` en Elementos: activa la superposición de la cuadrícula y mira las líneas, áreas y huecos con sus números
- Editor de Flexbox de las herramientas: cambia la alineación con los botones y copia el CSS que resulta

**Lo que te llevas:** Flexbox para una dimensión, Grid para dos.

### 07. Diseño adaptable y unidades

Una sola página que se ve bien en un teléfono y en una pantalla grande.

- La etiqueta `viewport`
- Unidades: `px`, `%`, `em`, `rem`, `vw`, `vh` y `ch`
- Primero el móvil (*mobile first*)
- Consultas de medios (`@media`) y puntos de quiebre
- Tamaños fluidos con `clamp`, `min` y `max`
- Consultas de contenedor (`@container`)

**Laboratorios**

- La página a distintos anchos: arrastra el borde y mira dónde se rompe y dónde cambia la maquetación
- Calculadora de unidades: cambia el tamaño de letra base y mira qué pasa con `em` y `rem`

**Prácticas**

- Modo de dispositivo (*Device toolbar*): mira la página personal en varios teléfonos y encuentra el ancho donde se rompe
- Pestaña Renderizado: emula una pantalla de impresión y un usuario que prefiere menos movimiento
- Panel Estilos: ubica la regla `@media` que se activa en cada ancho

**Lo que te llevas:** Diseñar para el teléfono primero y agregar espacio después.

## Parte 3 · Para todos y en internet

Una página que todos pueden usar, que recibe datos con formularios, que queda publicada gratis y que los buscadores y las redes entienden.

### 08. Accesibilidad del marcado

Contraste, textos alternativos, foco y teclado: una página que se puede usar sin ver bien o sin ratón.

- Quiénes usan la web de otra manera: ver poco, no ver, no usar ratón, no oír
- Las pautas WCAG en lenguaje sencillo
- Contraste de color
- Textos alternativos: cuándo describir una imagen y cuándo no
- El foco visible y el orden con el teclado
- Enlaces y botones que dicen adónde llevan
- Lo justo de ARIA (la accesibilidad de aplicaciones está en Frontend)

**Laboratorios**

- Auditor de contraste en vivo: elige el color del texto y del fondo y mira si cumple
- Recorre la página personal solo con el teclado y encuentra dónde se pierde el foco

**Prácticas**

- Lighthouse, categoría Accesibilidad: audita la página personal, corrige dos hallazgos y vuelve a auditar. Qué observar: qué detecta la herramienta y qué no
- Emula deficiencias de visión (*Emulate vision deficiencies*) en Renderizado y revisa si la página se sigue entendiendo
- Mira el orden del foco con la vista de accesibilidad del panel Elementos

**Lo que te llevas:** Si funciona con teclado y con lector de pantalla, funciona mejor para todos.

### 09. Formularios en HTML puro

Campos, etiquetas, tipos de entrada y validación nativa del navegador, sin una línea de JavaScript.

- `form`, `action` y `method`: adónde van los datos
- `label`: cada campo con su nombre
- Tipos de entrada: texto, correo, número, fecha, casillas y opciones
- Validación nativa: `required`, `pattern`, `min`, `max`
- Mensajes de error y las pseudoclases `:invalid` y `:user-invalid`
- Agrupar con `fieldset` y `legend`
- Lo que el navegador no puede validar: la validación en el servidor está en Backend y APIs

**Laboratorios**

- Validación nativa: escribe datos inválidos en el formulario de contacto y mira qué mensaje da el navegador
- El teclado del teléfono según el tipo de campo: cambia el `type` y mira el teclado que aparece

**Prácticas**

- Consola: consulta `validity` de un campo inválido y mira qué regla falló
- Pestaña Red: envía el formulario de contacto a un servicio de prueba y mira la petición con sus datos y su método

**Lo que te llevas:** Usar lo que el navegador ya sabe hacer antes de escribir código.

### 10. Publicar gratis un sitio estático

De la carpeta en tu computador a una dirección en internet con GitHub Pages o Netlify.

- Qué es un sitio estático y qué es un servidor de archivos
- Lo mínimo de Git para publicar, con los comandos de cada sistema operativo (Git a fondo está en DevOps)
- GitHub Pages paso a paso (un sitio con plantillas y muchas páginas está en Jekyll y GitHub Pages)
- Netlify: arrastrar y soltar una carpeta
- Un dominio propio y HTTPS
- Revisar antes de publicar: enlaces rotos, peso y accesibilidad
- Dar de alta el sitio en los buscadores: lo ve el capítulo siguiente

**Laboratorios**

- El viaje de un archivo: sigue la página personal desde tu carpeta hasta la dirección pública

**Prácticas**

- Lighthouse completo sobre el sitio ya publicado: rendimiento, accesibilidad, buenas prácticas y SEO
- Pestaña Red sobre la dirección pública: mira los encabezados de la respuesta, el caché y que todo llegue por HTTPS

**Lo que te llevas:** Publicar pronto y seguido: un sitio estático no necesita servidor propio.

### 11. Que Google te encuentre y se vea bien al compartir

Las etiquetas y los atributos que ayudan a posicionar la página en los buscadores y que arman la tarjeta cuando alguien comparte el enlace.

- Cómo funciona un buscador: rastrear, indexar y ordenar
- Lo que más pesa: contenido útil, un `h1` claro, encabezados en orden y textos de enlace que dicen adónde llevan
- El `title` y la `meta description`: lo que aparece en el resultado de búsqueda
- `lang`, `alt` en las imágenes, direcciones legibles y la etiqueta `canonical`
- `robots.txt`, `meta robots` y el mapa del sitio (`sitemap.xml`)
- Datos estructurados con JSON-LD y schema.org: persona, artículo y preguntas frecuentes
- Open Graph (`og:title`, `og:description`, `og:image`) y las tarjetas de X: la vista previa en redes y chats
- La imagen para compartir: tamaño, proporción y peso
- Google Search Console: dar de alta el sitio, enviar el mapa y ver qué búsquedas te traen visitas
- Lo que no sirve: palabras clave repetidas, texto oculto y promesas de «primer lugar en Google»

**Laboratorios**

- Simulador de resultado de búsqueda: cambia el `title` y la `meta description` y mira cómo aparece en Google, con el texto que se corta
- Vista previa al compartir: edita las etiquetas Open Graph y mira la tarjeta en un chat, en Facebook, en LinkedIn y en X
- Generador de JSON-LD: llena los datos de la página personal y mira el bloque que resulta

**Prácticas**

- Panel Elementos: revisa el `head` de un sitio de noticias y encuentra su `title`, su descripción, sus etiquetas Open Graph y su JSON-LD
- Prueba de resultados enriquecidos de Google con la página personal publicada. Qué observar: qué datos estructurados detecta y qué advertencias da
- Lighthouse, categoría SEO, sobre el sitio publicado: corrige un hallazgo y vuelve a auditar

**Lo que te llevas:** Escribir para las personas y etiquetar para las máquinas: el buscador y la red social leen el `head`.
