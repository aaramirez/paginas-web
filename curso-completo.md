# Páginas web

> Cómo llega una página a tu pantalla y cómo se hace una: HTML semántico, CSS, Flexbox y Grid, diseño adaptable, accesibilidad, formularios, publicar gratis un sitio estático y que Google lo encuentre y se vea bien al compartirlo.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/paginas-web/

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

---

# Cómo llega una página a tu pantalla

*Escribes una dirección, aprietas Enter y en menos de un segundo aparece una página con fotos, colores y letras. Lo que viajó por la red no fue una imagen: fueron unos archivos de texto. Este capítulo sigue ese viaje paso a paso, con la página personal de Rocío Andrade como ejemplo: qué dice cada parte de la dirección, a quién le pide el navegador los archivos, qué recibe y cómo convierte ese texto en los puntos de color de tu pantalla. Al final sabrás por qué una página tarda en cargar y cómo mirarlo con las herramientas que ya trae tu navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html.

## Qué es una página web: archivos de texto que viajan por la red

Rocío Andrade es ilustradora y diseñadora gráfica en Medellín. Tiene una página personal con su retrato, su experiencia, sus proyectos y una forma de escribirle. Su dirección es `https://rocio-andrade-ejemplo.github.io/`. Rocío es un personaje inventado para este curso, y esa dirección también, pero su página existe: la vas a armar tú, capítulo a capítulo, y al final vas a tener la tuya.

Piensa en lo que pasa cuando alguien escribe esa dirección y aprieta Enter. Aparece una página con una foto, títulos, colores y listas. Parece que la página viajó por la red tal como la ves. No es así.

> **Imagínalo así.** Cuando compras un mueble para armar, no te llega el mueble: te llega una caja con piezas y un folleto de instrucciones. El mueble lo armas tú, en tu casa, con tus herramientas. Una página web llega igual. Por la red viajan las piezas (el texto, las fotos) y las instrucciones (qué es cada cosa y cómo debe verse). Quien arma la página que ves es tu **navegador**, en tu computador o en tu teléfono.

Un **navegador** (*browser*) es el programa con el que visitas páginas: Chrome, Edge, Firefox o Safari. Una **página web** (*web page*) es un documento que el navegador pide por la red y muestra en la pantalla. Un **sitio web** (*website*) es un conjunto de páginas que se enlazan entre sí, como las tres de Rocío: Inicio, Proyectos y Contacto. Y el computador que guarda esos archivos y los entrega a quien los pida se llama **servidor** (*server*).

Lo importante es esto: la página de Rocío es, ante todo, un archivo de texto. Si lo abrieras con el Bloc de notas, verías algo así:

```
<h1>Rocío Andrade</h1>
<p>Ilustradora y diseñadora gráfica en Medellín</p>
<img src="img/rocio-400.jpg" alt="Retrato de Rocío Andrade">
```

Son palabras normales con unas marcas entre `<` y `>` que dicen qué es cada cosa: un título, un párrafo, una imagen. Ese lenguaje de marcas se llama HTML y lo vas a escribir desde el capítulo 2. La foto no está dentro del texto: el texto solo dice dónde buscarla (`img/rocio-400.jpg`), y el navegador hace otro pedido para traerla. Una página, entonces, son varios archivos que viajan por separado y que tu navegador junta al final.

*Diagrama: **El viaje del URL al píxel.** Tres participantes arriba: tu navegador, el servicio de nombres (DNS) y el servidor de la página. El tiempo corre hacia abajo. ① El navegador pregunta al DNS qué dirección numérica tiene `rocio-andrade-ejemplo.github.io`. ② El DNS responde con un número. ③ El navegador abre una conexión segura con el servidor. ④ Pide el archivo con `GET /`. ⑤ El servidor responde `200 OK` y manda el HTML. ⑥ Al leer el HTML, el navegador descubre que faltan la foto y otras piezas, y las pide. ⑦ Llegan. A la derecha, la última fase ocurre solo en tu equipo, sin red: armar el árbol, aplicar los estilos, calcular dónde va cada cosa y pintar los píxeles.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-diagrama-1))

Ese viaje tiene dos mitades. La primera es de la red: encontrar el servidor, pedirle los archivos y recibirlos. La segunda es de tu equipo: leer el texto y convertirlo en una imagen. Este capítulo recorre las dos, pero se detiene más en la segunda, porque es la que vas a controlar cuando escribas tu página.

## El URL por partes

Todo empieza con la dirección. Su nombre técnico es **URL** (*Uniform Resource Locator*, localizador uniforme de recursos): la dirección completa de un archivo en la red. La escribes en la barra de arriba del navegador, la copias en un chat o la tocas cuando haces clic en un enlace.

> **Imagínalo así.** Una dirección postal se lee por partes: el país, la ciudad, la calle, el número de la casa y, a veces, «apartamento 302» o «a la atención de Rocío». Cada parte acota más la anterior. Un URL funciona igual: dice cómo llegar, a qué edificio, a qué puerta y, si hace falta, a qué parte de la página.

Toma esta dirección, que lleva a la página de proyectos de Rocío:

```
https://rocio-andrade-ejemplo.github.io/proyectos.html?vista=lista#cuentos-del-rio
```

Se lee de izquierda a derecha:

- `https` es el **esquema** o **protocolo** (*scheme*): el idioma con el que el navegador le va a hablar al servidor. `https` es la versión cifrada de `http`, y es la que muestra el candado. Cuando abras tu página con doble clic, en el capítulo 2, vas a ver otro esquema: `file`, que significa «un archivo de este mismo computador», sin red de por medio.
- `rocio-andrade-ejemplo.github.io` es el **dominio** (*domain*) o nombre del servidor: a qué computador le vas a pedir el archivo. Se lee de derecha a izquierda: `io` es la terminación, `github.io` es el servicio de GitHub que publica páginas gratis y `rocio-andrade-ejemplo` es la parte de Rocío.
- Entre el dominio y la ruta puede ir un **puerto** (*port*), como en `localhost:8000`: el número de la «puerta» del servidor. Casi nunca se escribe, porque cada esquema tiene uno por omisión: 443 para `https` y 80 para `http`.
- `/proyectos.html` es la **ruta** (*path*): qué archivo, dentro de ese servidor. Si la ruta es solo `/`, el servidor entrega su página principal, que casi siempre se llama `index.html`.
- `?vista=lista` son los **parámetros** o la **consulta** (*query string*): datos extra para el servidor, en pares `nombre=valor` separados por `&`. Los buscadores los usan mucho: en una búsqueda, lo que escribiste viaja en un parámetro.
- `#cuentos-del-rio` es el **fragmento** (*fragment*): una parte de la página. Este no viaja al servidor. Lo usa solo el navegador, para saltar a la sección que tenga ese nombre.

*Diagrama: **El URL por partes.** La dirección `https://rocio-andrade-ejemplo.github.io/proyectos.html?vista=lista#cuentos-del-rio` en una sola fila, con cada parte en su color: el esquema, el dominio, la ruta, los parámetros y el fragmento. Debajo de cada parte, una pregunta que responde: «¿en qué idioma?», «¿a qué servidor?», «¿qué archivo?», «¿con qué datos extra?» y «¿qué parte de la página?». Una llave abajo marca qué viaja al servidor (del esquema a los parámetros) y qué se queda en el navegador (el fragmento). Arriba, en gris, el puerto que no se escribe: 443. Al pie, cómo se ve la dirección cuando abres tu página con doble clic: empieza con `file:///`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-diagrama-2))

Hay reglas que conviene saber desde ya. Los espacios y las letras con tilde no viajan tal cual: el navegador los convierte en códigos, y `ó` se vuelve `%C3%B3`. Por eso los nombres de archivo de este curso van sin tildes, sin espacios y en minúsculas: `rocio-400.jpg`, no `Rocío 400.JPG`. El dominio no distingue mayúsculas de minúsculas, pero la ruta, en la mayoría de los servidores, sí. Y el URL es una norma con dueño: la mantiene el grupo **WHATWG** (*Web Hypertext Application Technology Working Group*), el mismo que mantiene HTML, en un documento público llamado URL Standard.

> **Laboratorio interactivo: Desarma un URL: cambia el protocolo, el dominio, la ruta y los parámetros y mira qué representa cada parte**
>
> Elige cada parte en las listas, o escribe una dirección completa en el campo de texto. El laboratorio la separa con el mismo lector de direcciones que usa tu navegador, pinta cada parte con su color y explica qué hace. Prueba un parámetro con tilde y mira cómo viaja, y prueba `file` para ver la dirección de un archivo de tu propio computador.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-lab-2

## DNS, la petición y la respuesta, en una línea cada uno

Con el URL leído, el navegador sabe a qué servidor ir y qué pedirle. Lo que pasa en la red se cuenta en otros cursos de esta biblioteca. Aquí va en una línea cada paso, lo justo para seguir el viaje.

- **DNS** (*Domain Name System*, sistema de nombres de dominio). Las computadoras se encuentran por números, no por nombres. El DNS es la guía que traduce `rocio-andrade-ejemplo.github.io` a una **dirección IP** (*IP address*) como `185.199.108.153`, que es una de las de GitHub Pages. Cómo funcionan el DNS, las direcciones IP y la red que hay debajo está en [«Cómo funciona un telco», capítulo 9](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).
- **La conexión.** El navegador abre una conexión con ese número y, si el esquema es `https`, la cifra con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) para que nadie en el camino pueda leer ni cambiar lo que viaja.
- **La petición** (*request*). El navegador le habla al servidor en **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) y le dice, en esencia, «dame `/proyectos.html`». El verbo de esa petición es `GET`, «obtener».
- **La respuesta** (*response*). El servidor contesta con un **código de estado** (*status code*), unas líneas de datos sobre el archivo llamadas **encabezados** (*headers*) y el archivo mismo. `200` quiere decir «aquí está»; `404`, «no existe». HTTP por dentro, con sus métodos, códigos y encabezados, está en [«Backend y APIs», capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html).

Uno de esos encabezados importa mucho para este curso: **`content-type`** (tipo de contenido). Le dice al navegador qué clase de archivo le están mandando, para que sepa qué hacer con él. Si dice `text/html`, el navegador lo lee como una página; si dice `image/jpeg`, lo dibuja como una foto.

Un detalle de historia, en una línea: la web nació como una red de documentos enlazados que Tim Berners-Lee propuso en el CERN en 1989, y esa historia se cuenta en [«Aplicaciones web», capítulo 1](https://aaramirez.github.io/aplicaciones-web/01-la-web-de-documentos.html).

### Práctica (en la terminal): Mira la respuesta de un servidor con `curl -I`

Vas a pedirle a un servidor público solo los encabezados de su respuesta, sin el contenido, para ver el código de estado y el `content-type`. `curl` es un programa que ya viene en Windows 10 y 11, en macOS y en casi todas las distribuciones de Linux. En Windows, abre PowerShell y escribe `curl.exe`, con la extensión: en PowerShell, `curl` a secas es otro comando.

```
# Windows (PowerShell)
curl.exe -I https://example.com
curl.exe -I https://example.com/no-existe

# macOS y Linux
curl -I https://example.com
curl -I https://example.com/no-existe
```

1. Ejecuta el primer comando y busca la primera línea y la que empieza con `Content-Type`.
2. Ejecuta el segundo, que pide una ruta que no existe, y compara la primera línea.
3. Si quieres, prueba con la dirección de cualquier sitio que visites seguido.

Así respondió el primero en esta máquina en diciembre de 2026 (la fecha y otras líneas cambian en cada consulta):

```
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 03:44:52 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
last-modified: Tue, 01 Dec 2026 17:44:20 GMT
allow: GET, HEAD
Accept-Ranges: bytes
Age: 8
cf-cache-status: HIT
```

**Qué observar:** la primera línea trae el código de estado: `200 OK` para la página principal y `404 Not Found` para la ruta inventada. En las dos, `Content-Type: text/html; charset=utf-8` le avisa al navegador que lo que viene es una página escrita con la codificación UTF-8 (la vas a declarar en tu propia página en el capítulo 2). El resto de los encabezados son datos para el navegador y para los equipos del camino; algunos, como `Server: cloudflare`, quedan para investigar al final del capítulo.

## HTML, CSS y JavaScript: contenido, presentación y comportamiento

Cuando la respuesta llega, el navegador recibe archivos de tres lenguajes. Cada uno se encarga de una cosa distinta, y conviene tenerlos separados desde el primer día.

> **Imagínalo así.** Piensa en una casa. Primero están las paredes, las habitaciones y las puertas: dicen qué es cada espacio, la cocina, el baño, el dormitorio. Después viene la pintura, el piso y las cortinas: cómo se ve cada espacio. Y al final la instalación eléctrica: los interruptores que hacen que algo pase cuando los tocas. Puedes pintar de nuevo sin tirar paredes, y una casa sin luz eléctrica sigue siendo una casa.

- **HTML** (*HyperText Markup Language*, lenguaje de marcado de hipertexto) son las paredes: el **contenido** y qué es cada cosa. «Esto es el título principal», «esto es una lista», «esto es un enlace a la página de proyectos».
- **CSS** (*Cascading Style Sheets*, hojas de estilo en cascada) es la pintura: la **presentación**. «Los títulos van en color terracota», «el menú va en una fila», «en un teléfono, la foto va arriba del texto».
- **JavaScript** es la electricidad: el **comportamiento**. «Cuando toquen este botón, abre el menú», «cuando escriban en el buscador, muestra sugerencias».

Mira la misma pieza de la página de Rocío en los tres lenguajes. Primero, el HTML, que dice qué es:

```
<h1>Rocío Andrade</h1>
```

Después, el CSS, que dice cómo se ve, y el JavaScript, que dice qué hace:

```
/* CSS: cómo se ve */
h1 { color: #b4472f; font-size: 2.5rem; }
```

```
// JavaScript: qué hace (la página de Rocío no lo necesita)
document.querySelector("h1").addEventListener("click", () => alert("¡Hola!"));
```

El HTML solo dice que «Rocío Andrade» es el título principal de la página. El CSS dice que ese título es grande y de color terracota. El JavaScript haría aparecer un saludo al tocarlo. La página de Rocío no tiene ni una línea de JavaScript, y no le hace falta: un currículo en línea, con fotos, enlaces y un formulario de contacto, se hace completo con HTML y CSS. Este curso tampoco lo usa. Si después quieres aprender a programar el comportamiento de una página, JavaScript tiene [su propio curso](https://aaramirez.github.io/javascript/temario.html).

*Diagrama: **Contenido, presentación y comportamiento.** Tres capas apiladas sobre la misma página de Rocío. Abajo, HTML: la página sin estilo, con el título, el párrafo y la lista en letra negra sobre fondo blanco, y una etiqueta «qué es cada cosa». En el medio, CSS: la misma página con colores, la foto redonda y el menú en una fila, y la etiqueta «cómo se ve». Arriba, en línea punteada, JavaScript: «qué pasa cuando tocas algo», con la nota «este curso no lo usa». A la derecha, una flecha: cada capa se puede quitar o cambiar sin romper la de abajo.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-diagrama-3))

¿Por qué separarlos? Por la misma razón que en la casa. Si mañana Rocío quiere otro color, cambia una línea de CSS y no toca su texto. Si cambia de trabajo, edita el HTML y el diseño sigue igual. Y si algo falla en el CSS o en el JavaScript, el contenido sigue ahí, legible. Ese es el patrón de este capítulo, y lo vas a usar en todo el curso.

## El navegador por dentro: el árbol del DOM, los estilos, la maquetación y el pintado

Ya llegó el HTML. Ahora empieza la segunda mitad del viaje, la que ocurre en tu equipo sin red de por medio. El navegador tiene que convertir un texto con marcas en una imagen hecha de **píxeles** (*pixels*), los puntitos de color que forman tu pantalla. Lo hace en varios pasos, siempre en el mismo orden.

> **Imagínalo así.** Vuelve al mueble para armar. Primero lees el folleto y separas las piezas: tablas, tornillos, puertas, cada una con su lugar en el conjunto. Después decides los acabados: esta puerta va en blanco, esa manija en negro. Luego mides y marcas dónde va cada pieza en la pared. Y al final pintas. Si después cambias la medida de una tabla, tienes que volver a medir y a pintar lo que se movió.

**1. Leer el HTML y armar el árbol.** El navegador lee el texto de arriba abajo y lo **analiza** (*parse*): reconoce cada marca y arma con ellas una estructura en forma de árbol, en la que cada elemento está dentro de otro. Esa estructura se llama **DOM** (*Document Object Model*, modelo de objetos del documento). En la página de Rocío, el documento contiene el cuerpo; el cuerpo contiene el título, los párrafos y las listas; cada lista contiene sus elementos. El DOM es lo que el navegador entendió de tu HTML, y no siempre es idéntico a lo que escribiste: en el capítulo 2 vas a ver que, si cierras mal una marca, el navegador arregla el árbol a su manera.

**2. Leer el CSS y calcular los estilos.** Mientras lee el HTML, el navegador encuentra los enlaces a las hojas de estilo y las pide. Con ellas arma otra estructura, el **CSSOM** (*CSS Object Model*, modelo de objetos de CSS), y decide para cada elemento del DOM cuáles reglas le tocan: este título es terracota, este párrafo tiene tal letra. Junta los dos árboles en uno solo con lo que se va a ver, el **árbol de renderizado** (*render tree*). Lo que está oculto no entra.

**3. La maquetación.** Con cada elemento y su estilo, el navegador calcula la geometría: dónde empieza cada caja, qué ancho y qué alto tiene, dónde se corta cada línea de texto. Ese paso se llama **maquetación** (*layout*; en Firefox, *reflow*). Depende del ancho de la ventana: por eso, si giras el teléfono, el navegador vuelve a maquetar.

**4. El pintado.** Con las posiciones listas, el navegador **pinta** (*paint*): rellena los fondos, dibuja los bordes, el texto y las imágenes. Lo hace en varias capas, como las hojas transparentes de un retroproyector.

**5. La composición.** Al final, junta esas capas en el orden correcto y entrega la imagen terminada a la pantalla. Ese último paso se llama **composición** (*compositing*), y suele hacerlo la tarjeta gráfica.

*Diagrama: **El navegador por dentro.** Dos entradas a la izquierda: el archivo HTML y el archivo CSS. El HTML pasa por «analizar» y se convierte en el árbol del DOM, dibujado con el documento, el cuerpo, el título, un párrafo y una lista. El CSS se convierte en el CSSOM. Las dos ramas se juntan en el árbol de renderizado. De ahí sale una fila de tres pasos: maquetación (cajas con medidas), pintado (cajas con color) y composición (capas apiladas), que termina en la pantalla con la página de Rocío. Debajo, una flecha de regreso: si cambia el ancho de la ventana, se repiten la maquetación, el pintado y la composición.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-diagrama-4))

Todo ese trabajo se repite cada vez que algo cambia. Si cambias el tamaño de la ventana, el navegador maqueta y pinta de nuevo. Si solo cambia un color, se salta la maquetación y pinta. Los navegadores hacen esto decenas de veces por segundo sin que lo notes. Cada familia de navegadores tiene su propio **motor de renderizado** (*rendering engine*) que hace estos pasos, con nombres que verás en las preguntas para investigar.

> **Laboratorio interactivo: Del URL al píxel, animado: escribe una dirección y sigue cada paso hasta que la página aparece**
>
> Escribe una dirección (o deja la de Rocío) y toca «Ir» para ver el viaje completo, o «Paso a paso» para avanzar de a uno. A la izquierda, cada paso se enciende cuando ocurre; a la derecha, la página se va armando: primero texto sin estilo, después con colores, después con su lugar y al final pintada. Cambia la conexión o marca que ya visitaste el sitio y compara el tiempo total. Los tiempos son simulados, para comparar casos: no son una medición.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-lab-1

### Práctica (en el navegador): Ubica la maquetación y el pintado en la pestaña Rendimiento

Vas a grabar la carga de una página con la pestaña **Rendimiento** (*Performance*) de las herramientas del desarrollador de Chrome o Edge, que se abren con F12 (en macOS, Cmd+Option+I). Usa una página sencilla, como `https://example.com`, para que la grabación se lea fácil.

1. Abre la página, abre las herramientas con F12 y elige la pestaña **Rendimiento**. Si no la ves, búscala en el botón `»`.
2. Toca el botón de recargar y grabar (*Record and reload*), el de la flecha circular. Chrome recarga la página, graba unos segundos y se detiene solo.
3. En el resultado, busca la pista **Principal** (*Main*) y amplía con la rueda del ratón el tramo del principio.
4. Busca los bloques violetas, de maquetación (*Layout*), y los verdes, de pintado (*Paint*). Con el ratón encima, cada bloque dice su nombre y cuánto tardó.

**Qué observar:** en la pista Principal aparecen, en este orden, el análisis del HTML (*Parse HTML*), el cálculo de estilos (*Recalculate Style*), la maquetación y el pintado: los mismos pasos de esta sección. En una página tan chica son bloques angostos, que hay que ampliar para verlos: casi todo el tiempo de la grabación es espera de red. Según la versión, Chrome en español puede mostrar estos bloques con otros nombres (por ejemplo, «Diseño» para *Layout*); los colores son los mismos. Firefox tiene un perfilador equivalente en su pestaña Rendimiento.

## Por qué una página tarda en cargar

Ahora que conoces el viaje entero, la pregunta «¿por qué tarda?» tiene varias respuestas, una por cada tramo.

> **Imagínalo así.** Pedir una página se parece a pedir el almuerzo a domicilio para toda la oficina. Tarda más si el restaurante queda lejos, si el pedido es grande, si hay que hacer varios viajes porque no cabe todo en la moto, y si alguien tiene que esperar a que llegue la bebida para empezar a comer. Cada una de esas esperas tiene su equivalente en la web.

- **La distancia y las idas y vueltas.** Cada pregunta al DNS, cada conexión y cada petición es un viaje de ida y vuelta por la red. Ese tiempo de ida y vuelta se llama **latencia** (*latency*). Si el servidor está lejos, o si la conexión es un móvil con mala señal, cada viaje cuesta más.
- **El peso.** Cada archivo tiene un tamaño, y en una conexión lenta un archivo grande tarda en bajar. Las imágenes suelen ser lo más pesado de una página.
- **La cantidad de archivos.** El HTML llega primero, y solo al leerlo el navegador descubre que necesita la hoja de estilos, las fuentes y las fotos. Son más idas y vueltas, aunque el navegador pide varias a la vez.
- **Lo que bloquea.** El navegador no pinta la página hasta tener el CSS, para no mostrarla sin estilos y redibujarla después. Por eso una hoja de estilos lenta retrasa todo, aunque el HTML ya haya llegado. Un archivo de JavaScript, según cómo se cargue, también puede frenar la lectura del HTML.
- **El servidor y tu equipo.** Un servidor que demora en preparar la respuesta, o un teléfono viejo que tarda en maquetar y pintar, suman su parte.

*Diagrama: **La cascada de peticiones de una página.** Una línea de tiempo de izquierda a derecha, con una fila por archivo, como la columna «Cascada» de la pestaña Red. Primera fila: el HTML, con su tramo de DNS, conexión, espera y descarga. Debajo, empezando solo cuando el HTML ya se leyó: la hoja de estilos, el retrato y la imagen del proyecto destacado, en paralelo. Una línea vertical marca el primer pintado, que ocurre después de que llega la hoja de estilos, no antes. A la derecha, el peso de la página de inicio del capítulo 2, medido: el HTML, 2,1 kB; las dos imágenes, 25,9 kB.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html#01-diagrama-5))

Para tener una referencia: la página de inicio de Rocío, tal como queda al terminar el capítulo 2, son tres archivos. El HTML pesa 2.098 bytes, unos 2,1 kB, y las dos imágenes juntas, 25.909 bytes, unos 25,9 kB, medidos en esta máquina en la carpeta del capítulo 2. Las fotos pesan doce veces más que todo el texto. Una página típica de internet es mucho más grande: según el Web Almanac 2024 de HTTP Archive, que analiza millones de sitios, la página mediana en un teléfono hace 66 peticiones y pesa unos 2.311 kB, unas ochenta veces más que la de Rocío. Por eso una página hecha a mano, con poco peso y pocos archivos, suele cargar rápido sin ningún truco.

Medir la velocidad de una aplicación grande, con las métricas que Google usa para evaluarla (las *Core Web Vitals*), es tema de [«Frontend», capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html). Aquí alcanza con saber mirar qué archivos se pidieron, cuánto pesó cada uno y cuál tardó más.

### Práctica (en el navegador): Las peticiones de una página en la pestaña Red

Vas a recargar una página con la pestaña **Red** (*Network*) abierta y a encontrar el documento HTML, las hojas de estilo y las imágenes. Usa dos páginas: `https://example.com`, que es mínima, y la portada de un sitio de noticias que leas.

1. Abre la portada del sitio de noticias, abre las herramientas con F12 (en macOS, Cmd+Option+I) y elige la pestaña **Red**.
2. Marca la casilla «Inhabilitar caché» (*Disable cache*), para que el navegador no use copias guardadas, y recarga la página con F5.
3. Mira la barra de abajo: dice cuántas peticiones hizo (*requests*) y cuántos datos se transfirieron (*transferred*).
4. Haz clic en el encabezado de la columna **Tiempo** (*Time*) para ordenar las peticiones de la más lenta a la más rápida. Mira el tipo de la primera.
5. Usa los filtros de arriba, **Doc**, **CSS** e **Img**, para ver solo el documento, solo las hojas de estilo y solo las imágenes.
6. Haz clic en la fila del documento y, en la pestaña **Encabezados** (*Headers*), busca el código de estado y el `content-type`.
7. Repite todo con `https://example.com`.

**Qué observar:** el sitio de noticias hace decenas o cientos de peticiones, y la más lenta casi nunca es el HTML: suele ser una imagen, un anuncio o un archivo de JavaScript de otro dominio. `example.com`, en cambio, hace una sola petición (dos, si el navegador pide también el ícono de la pestaña). En la columna **Cascada** (*Waterfall*) se ve que el documento llega primero y que el resto empieza cuando el navegador ya leyó el HTML. Los números cambian en cada recarga y en cada sitio. Con la caché activada, una segunda visita transfiere mucho menos: los archivos ya estaban guardados.

> **En la práctica.** **«La página no carga»**. Es una de las quejas más comunes en cualquier empresa, la diga un cliente, un vendedor o alguien de finanzas. Con lo de este capítulo se puede ordenar la búsqueda antes de llamar a sistemas. Si el navegador dice que no encuentra el sitio, el problema está en el nombre: el DNS no lo resuelve o el dominio está mal escrito. Si la pestaña Red muestra el documento con un `404`, la ruta no existe; con un `500` o un `503`, el servidor tiene un problema. Si el documento llega con `200` pero la página se ve sin estilos o sin fotos, faltó algún archivo y la pestaña Red lo muestra en rojo. Y si todo llega pero tarda, la columna Cascada dice qué archivo fue el lento. Los equipos de soporte web hacen esta misma secuencia, en este orden, y la captura de la pestaña Red es lo primero que piden.

## Lo que te llevas

**Separar contenido, presentación y comportamiento.** Una página web no viaja como imagen: viajan archivos de texto y de imagen, y tu navegador los arma. El URL dice cómo llegar: el esquema, el dominio, la ruta, los parámetros y el fragmento, que se queda en el navegador. El DNS traduce el nombre a un número, el navegador abre una conexión, pide el archivo con HTTP y recibe un código de estado, unos encabezados (entre ellos, `content-type`) y el archivo. Después, ya sin red, el navegador analiza el HTML y arma el árbol del DOM, calcula los estilos con el CSS, maqueta cada caja y pinta los píxeles. La página tarda por la latencia, el peso, la cantidad de archivos y lo que bloquea el pintado, y todo eso se ve en la pestaña Red. HTML dice qué es cada cosa, CSS cómo se ve y JavaScript qué hace; mantenerlos separados permite cambiar uno sin romper los otros. En el capítulo siguiente escribes tu primera página.

## Pruébate

### Pruébate

- **¿Qué viaja por la red cuando abres una página: una imagen de la página o otra cosa?**
  Respuesta: Viajan archivos: el HTML (texto con marcas), las hojas de estilo y las imágenes, cada uno en su propia petición. El navegador los junta y dibuja la página en tu equipo.
- **La dirección de los proyectos de Rocío termina en `#cuentos-del-rio`. ¿Esa parte se envía al servidor? ¿Para qué sirve?**
  Respuesta: No. Es el fragmento, y lo usa solo el navegador para saltar a esa parte de la página.
- **¿Qué significa que un servidor responda `404` y qué te dice el encabezado `content-type`?**
  Respuesta: `404` significa que el archivo pedido no existe en ese servidor. `content-type` dice qué clase de archivo llega (por ejemplo, `text/html` o `image/jpeg`), para que el navegador sepa cómo mostrarlo.
- **¿Qué es el DOM y por qué no es lo mismo que el archivo HTML?**
  Respuesta: Es el árbol de elementos que el navegador arma al leer el HTML. Es lo que el navegador entendió: si el HTML tiene errores, el navegador los corrige al armar el árbol, así que puede no coincidir con lo que escribiste.
- **Giras el teléfono y la página se reacomoda. ¿Qué pasos repite el navegador?**
  Respuesta: La maquetación (calcula de nuevo dónde va cada caja con el nuevo ancho), el pintado y la composición. El HTML y el CSS no se vuelven a pedir.
- **¿Por qué una hoja de estilos lenta puede retrasar toda la página, aunque el HTML ya haya llegado?**
  Respuesta: Porque el navegador no pinta la página hasta tener el CSS, para no mostrarla sin estilos y tener que redibujarla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una red de entrega de contenidos (CDN) y por qué `example.com` responde con `Server: cloudflare`?
   Pista: busca «qué es un CDN» y «edge server».
2. ¿Qué son Blink, Gecko y WebKit, y qué navegador usa cada uno?
   Pista: busca «motor de renderizado navegadores».
3. ¿Qué cambió entre HTTP/1.1, HTTP/2 y HTTP/3, y por qué la respuesta de `curl -I` dice `HTTP/1.1`?
   Pista: busca «HTTP/2 multiplexación» y «curl --http2».
4. ¿Qué es la tarjeta gráfica (GPU) y por qué el navegador le encarga la composición?
   Pista: busca «GPU compositing browser».
5. ¿Quién administra las terminaciones de los dominios, como `.io`, `.com` o `.co`, y por qué `.example` está reservado?
   Pista: busca «ICANN dominios de nivel superior» y «[RFC 2606](https://www.rfc-editor.org/rfc/rfc2606)».

## Para saber más

### Para saber más

- [¿Qué es una URL?](https://developer.mozilla.org/es/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL) · la guía de MDN sobre las partes de una dirección, en español
- [How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work) · MDN recorre el viaje completo, del DNS al pintado, en inglés
- [Inside look at modern web browser (part 3)](https://developer.chrome.com/blog/inside-browser-part3) · cómo Chrome analiza, maqueta, pinta y compone una página, con dibujos, en inglés
- [Inspect network activity](https://developer.chrome.com/docs/devtools/network) · el tutorial oficial de la pestaña Red de Chrome, en inglés
- [Page Weight, Web Almanac 2024](https://almanac.httparchive.org/en/2024/page-weight) · cuánto pesan y cuántas peticiones hacen las páginas de internet, medido por HTTP Archive, en inglés

---

# Tu primera página y las herramientas del navegador

*Una página web es un archivo de texto que termina en .html. En este capítulo escribes el tuyo: abres un editor, armas la carpeta del proyecto y escribes la estructura mínima de un documento, con títulos, párrafos, listas, enlaces e imágenes. Es la primera versión de tu página personal, el proyecto que crece en todo el curso, con la de Rocío Andrade como ejemplo. Y conoces el taller que vas a usar en cada capítulo: las herramientas del desarrollador del navegador, que muestran lo que el navegador entendió de tu archivo, avisan cuando algo falla y dejan ver cada archivo que se pidió.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html.

## El editor de texto y la carpeta del proyecto

En el capítulo 1 viste que una página web es, ante todo, un archivo de texto. Eso quiere decir que para hacer una no necesitas ningún programa especial: alcanza con uno que escriba texto y lo guarde tal cual.

> **Imagínalo así.** Un procesador de textos, como Word, es una imprenta: guarda tus palabras junto con un montón de instrucciones invisibles sobre la letra, los márgenes y los colores, en un formato que solo él entiende. Un editor de texto es una libreta: guarda exactamente las letras que escribiste, ni una más. Para el navegador, tu página tiene que estar escrita en la libreta.

Un **editor de texto** (*text editor*) es un programa que guarda **texto plano** (*plain text*): solo los caracteres, sin formato. Todos los sistemas traen uno básico. En Windows es el Bloc de notas; en macOS es TextEdit, que hay que pasar a texto sin formato desde el menú Formato (*Make Plain Text*) antes de guardar. Sirven, pero cansan rápido. Para este curso conviene un **editor de código** (*code editor*): un editor de texto que pinta de colores las etiquetas, cierra solo lo que abres y muestra los archivos de la carpeta a un costado. El más usado es Visual Studio Code, gratuito, de Microsoft, para Windows, macOS y Linux. Hay otros, como Sublime Text, Notepad++ o Zed; el curso funciona con cualquiera.

Lo que no sirve es un procesador de textos. Si escribes tu página en Word o en Google Docs y la guardas, el archivo lleva adentro el formato del procesador, y el navegador muestra basura o nada.

Antes de escribir, haz visible la **extensión** (*file extension*) de los archivos: las letras después del punto, como `.html` o `.jpg`. Windows y macOS las ocultan por omisión, y entonces es fácil guardar `index.html.txt` sin darte cuenta. En el Explorador de archivos de Windows 11, activa Ver › Mostrar › Extensiones de nombre de archivo. En el Finder de macOS, Ajustes › Avanzado › Mostrar todas las extensiones de archivo.

Ahora, la carpeta. Una página no es un archivo suelto: es una **carpeta del proyecto** (*project folder*) con el HTML, las imágenes y, más adelante, los estilos. Lo que importa es dónde queda cada archivo respecto de los otros, porque los archivos se buscan entre sí por su ubicación. Descarga el proyecto del curso desde [pagina-personal.zip](https://aaramirez.github.io/paginas-web/pagina-personal.zip) y descomprímelo (en Windows, clic derecho › Extraer todo; en macOS, doble clic). Adentro hay una carpeta por capítulo. La de este es `cap02_tu_primera_pagina`:

```
cap02_tu_primera_pagina/
  index.html          la página de inicio
  proyectos.html      la lista de proyectos
  contacto.html       cómo escribirle a Rocío
  img/
    rocio-400.jpg     el retrato
    cuentos-del-rio-600.jpg, mercado-de-flores-600.jpg, cafe-de-la-esquina-600.jpg
  errores/            dos páginas rotas a propósito, para las prácticas
```

*Diagrama: **La carpeta del proyecto.** A la izquierda, la carpeta `cap02_tu_primera_pagina` abierta como un árbol: los tres archivos HTML, la carpeta `img` con las cuatro imágenes y la carpeta `errores` con sus dos páginas. A la derecha, lo que pasa al hacer doble clic en `index.html`: el navegador lo abre con una dirección que empieza con `file:///`, sin red ni servidor. Una flecha de `index.html` a `img/rocio-400.jpg` muestra que la página busca la foto por su ubicación dentro de la carpeta.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-1))

El primer archivo se llama `index.html` por una razón: es el nombre que los servidores entregan cuando la dirección termina en `/`, como viste en el capítulo 1. Ábrelo con doble clic y el navegador lo muestra. Mira la barra de direcciones: empieza con `file:///`, el esquema de un archivo de tu propio computador. No hay servidor ni red de por medio. Para ver un cambio, lo guardas en el editor y recargas el navegador con F5 (en macOS, Cmd+R). Abre también `index.html` en tu editor: así trabajarás todo el curso, con el editor a un lado y el navegador al otro.

## Etiquetas, atributos y anidamiento

Abre `index.html` en el editor. Es texto común con unas marcas entre `<` y `>`. Esas marcas son el HTML.

> **Imagínalo así.** Piensa en los frascos de una despensa con una etiqueta que dice qué hay adentro: «azúcar», «arroz», «café». La etiqueta no cambia el contenido, pero le dice a cualquiera qué es. Y los frascos chicos pueden ir dentro de una caja con otra etiqueta: «desayuno». HTML hace eso con el texto: lo envuelve en etiquetas que dicen qué es cada cosa, y las etiquetas pueden ir unas dentro de otras.

Una **etiqueta** (*tag*) es una marca entre `<` y `>`. Casi todas van en pareja: una **etiqueta de apertura** (*start tag*), como `<h1>`, y una **etiqueta de cierre** (*end tag*), igual pero con una barra, `</h1>`. Lo que queda en medio es el **contenido** (*content*). Las dos etiquetas con su contenido forman un **elemento** (*element*):

```
<h1>Rocío Andrade</h1>
```

Ese elemento dice: «Rocío Andrade es el título principal». El nombre de la etiqueta, `h1`, viene del inglés *heading 1*, encabezado de nivel 1.

Algunas etiquetas llevan datos extra, llamados **atributos** (*attributes*). Van dentro de la etiqueta de apertura, cada uno con su nombre, un signo igual y su **valor** (*value*) entre comillas:

```
<a href="proyectos.html">Proyectos</a>
```

Aquí, `a` es un enlace, `href` es el atributo que dice adónde lleva y `proyectos.html` es su valor. Un elemento puede tener varios atributos, separados por espacios, en cualquier orden.

Unos pocos elementos no tienen contenido ni etiqueta de cierre: se llaman **elementos vacíos** (*void elements*). El más común es la imagen, que solo necesita sus atributos:

```
<img src="img/rocio-400.jpg" width="400" height="400" alt="Retrato de Rocío Andrade">
```

*Diagrama: **Las partes de un elemento.** Arriba, `<a href="proyectos.html">Proyectos</a>` en letra grande, con llaves que nombran cada parte: la etiqueta de apertura, el nombre de la etiqueta (`a`), el atributo (`href`), su valor (`"proyectos.html"`), el contenido (`Proyectos`) y la etiqueta de cierre (`</a>`). Una llave abajo abarca todo: «el elemento». Debajo, un elemento vacío, `<img src="…" alt="…">`, con la nota «sin contenido y sin cierre».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-2))

Lo último es el **anidamiento** (*nesting*): un elemento puede ir dentro de otro, como los frascos dentro de la caja. Una lista contiene sus elementos; un párrafo puede contener un enlace:

```
<p><a href="contacto.html">Escríbeme para un encargo</a></p>
```

La regla es una sola: **lo último que abres es lo primero que cierras**. El enlace se abrió dentro del párrafo, así que se cierra antes que el párrafo. Las etiquetas se pueden meter unas en otras, pero no cruzar.

*Diagrama: **Anidar bien y anidar mal.** Dos columnas. A la izquierda, «bien»: `<p><a>…</a></p>`, dibujado como una caja del párrafo que contiene, entera, la caja del enlace. A la derecha, «mal»: `<p><a>…</p>`, con el enlace sin cerrar y su caja saliéndose por el borde de la del párrafo. Debajo de la columna mal, lo que hace el navegador: al ver `</p>` cierra el enlace y el párrafo, recuerda que el enlace quedó abierto y envuelve lo que sigue en una copia del mismo enlace, que aparece donde no lo escribiste.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-3))

¿Qué pasa si te equivocas? El navegador no se queja ni se detiene. HTML está hecho para tolerar errores: la especificación dice, paso a paso, cómo debe arreglar cada equivocación, y todos los navegadores la siguen igual. El problema es que el arreglo no siempre es el que querías, y el resultado puede verse muy distinto de lo que esperabas. El laboratorio lo muestra con la página de Rocío.

> **Laboratorio interactivo: Etiqueta mal cerrada: rompe el anidamiento y mira cómo el navegador corrige el árbol a su manera**
>
> La página de inicio de Rocío, entera. Elige un error de la lista (un enlace sin cerrar, un título sin cerrar, dos etiquetas cruzadas o un elemento de lista sin cerrar), o edita el código a mano. A la derecha ves la página como queda y, abajo, el árbol que armó el analizador de HTML de tu propio navegador, con lo que el navegador agregó marcado en naranja. La lectura cuenta cuántas etiquetas escribiste y cuántos elementos hay en el árbol.
>
> El código es el `index.html` de `cap02_tu_primera_pagina`. En la vista, las imágenes se ven más chicas para que entre la página.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-lab-2

## La estructura mínima: `doctype`, `html`, `head` y `body`

Toda página empieza con el mismo esqueleto. Este es el de la página de Rocío:

```
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Rocío Andrade</title>
</head>
<body>
  …aquí va todo lo que se ve…
</body>
</html>
```

Línea por línea:

- `<!doctype html>` es la **declaración de tipo de documento** (*document type declaration*). No es una etiqueta: es un aviso al navegador de que la página sigue el HTML actual. Sin ella, el navegador entra en el **modo de compatibilidad** (*quirks mode*), que imita los errores de los navegadores de fines de los noventa para no romper páginas viejas. Con ella, usa el **modo estándar** (*standards mode*). Va siempre en la primera línea.
- `<html lang="es">` es el **elemento raíz** (*root element*): contiene todo lo demás. El atributo `lang` dice en qué idioma está la página. Parece un detalle, pero lo usan los lectores de pantalla para pronunciar bien, los traductores automáticos para saber desde qué idioma traducir y los buscadores para mostrar la página a quien busca en español.
- `<head>` es la **cabecera del documento**: datos sobre la página que no se ven en ella.
- `<meta charset="utf-8">` declara la **codificación de caracteres** (*character encoding*): cómo se guardan las letras como números. UTF-8 sirve para todos los idiomas y es la que guardan los editores modernos. Sin esta línea, el navegador puede adivinar mal y mostrar `RocÃ­o` en lugar de `Rocío`. La especificación pide que esté dentro de los primeros 1.024 bytes del archivo, así que va primera en el `head`.
- `<title>` es el **título del documento**: el texto de la pestaña del navegador, el nombre del marcador si alguien guarda la página y el título azul en los resultados de búsqueda. En el capítulo 11 lo vas a cambiar por uno pensado para Google.
- `<body>` es el **cuerpo** (*body*): todo lo que se ve en la página.

*Diagrama: **La estructura mínima y dónde se ve cada parte.** A la izquierda, el esqueleto de la página como cajas anidadas: `<!doctype html>` arriba, suelto; la caja `html` (con `lang="es"`) contiene la caja `head`, con `meta charset` y `title`, y la caja `body`. A la derecha, una ventana de navegador. Flechas: de `title` a la pestaña, que dice «Rocío Andrade»; de `body` al área de la página; arriba, una nota sobre el `head`: «no se ve: lo leen el navegador, los lectores de pantalla y los buscadores». Arriba a la izquierda, `doctype` con la nota «modo estándar».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-4))

Puedes escribir las etiquetas en mayúsculas o en minúsculas: a HTML le da igual. La costumbre, y la de este curso, es usar minúsculas. Los espacios y saltos de línea de más tampoco cambian nada en la página: el navegador junta varios espacios seguidos en uno solo. Por eso los programadores **sangran** (*indent*) el código, con espacios al principio de la línea, para que se vea qué está dentro de qué. El navegador no lo nota; las personas sí.

## Títulos, párrafos, listas, enlaces e imágenes

Con el esqueleto listo, el `body` se llena con cinco tipos de elementos. Son los mismos que usa cualquier documento, de una carta a un currículo.

> **Imagínalo así.** Piensa en el currículo en papel. Tiene un nombre arriba, grande. Después, títulos de sección, como «Experiencia» o «Formación». Debajo de cada uno, párrafos y listas. Hay una foto, y al pie, un correo o un teléfono para escribirte. Una página personal es ese mismo papel, con la ventaja de que los datos de contacto se pueden tocar.

**Títulos.** HTML tiene seis niveles de **encabezados** (*headings*), de `<h1>` a `<h6>`. El `h1` es el título de toda la página, y lo normal es que haya uno solo. Los `h2` son las secciones, los `h3` las subsecciones, y así. En la página de Rocío, su nombre es el `h1`; «Experiencia», «Habilidades» y «Formación» son `h2`, y cada trabajo es un `h3`. El nivel dice la jerarquía, no el tamaño: que se vea más grande o más chico lo decide el CSS. Cómo ordenar los encabezados y por qué importa tanto es tema del capítulo 3.

**Párrafos.** Cada bloque de texto va en un **párrafo** (*paragraph*), `<p>`. El navegador deja un espacio entre uno y otro. Si quieres separar dos ideas, son dos párrafos; un salto de línea dentro del editor no basta, porque el navegador lo convierte en un espacio.

**Listas.** Hay dos tipos. La **lista sin orden** (*unordered list*), `<ul>`, es para cosas donde el orden no importa, como las habilidades de Rocío; el navegador les pone viñetas. La **lista ordenada** (*ordered list*), `<ol>`, es para cosas donde sí importa, como su experiencia, de la más reciente a la más antigua; el navegador las numera. En las dos, cada elemento va en un `<li>` (*list item*, elemento de lista):

```
<h2>Habilidades</h2>
<ul>
  <li>Ilustración digital</li>
  <li>Acuarela</li>
  <li>Tipografía</li>
</ul>
```

**Enlaces.** El **enlace** (*link*) es lo que hace web a la web. Se escribe con `<a>` (de *anchor*, ancla) y su atributo `href` dice adónde lleva. Puede ser otra página del mismo sitio, como `proyectos.html`; una dirección completa de otro sitio, como `https://example.com`, o una dirección de correo con el esquema `mailto:`, que abre el programa de correo con el destinatario ya escrito. Así es el enlace de la página de contacto de Rocío, con un dominio de ejemplo que no existe:

```
<p>Escríbeme a <a href="mailto:rocio@rocioandrade.example">rocio@rocioandrade.example</a>.</p>
```

El texto del enlace importa: es lo que la persona lee para decidir si lo toca. «Ver todos los proyectos» dice adónde lleva; «haz clic aquí», no.

**Imágenes.** La **imagen** (*image*) se escribe con `<img>`, un elemento vacío. Sus atributos hacen todo el trabajo:

- `src` (de *source*, fuente) dice dónde está el archivo de la imagen. La imagen no va dentro del HTML: el navegador la pide aparte, como viste en el capítulo 1.
- `alt` es el **texto alternativo** (*alternative text*): lo que la imagen comunica, escrito con palabras. Lo lee en voz alta un lector de pantalla, lo muestra el navegador si la imagen no carga y lo usan los buscadores. Por ahora, la página de Rocío lleva textos simples, como «Retrato de Rocío Andrade»; en el capítulo 8 los vas a reescribir para que describan lo que importa.
- `width` y `height` dicen el ancho y el alto en píxeles. Con ellos, el navegador reserva el espacio de la imagen antes de que llegue, y el texto no salta cuando por fin aparece.

```
<img src="img/rocio-400.jpg" width="400" height="400" alt="Retrato de Rocío Andrade">
<h1>Rocío Andrade</h1>
<p>Ilustradora y diseñadora gráfica en Medellín</p>
```

Con esos cinco elementos, la página de Rocío ya está completa en contenido: su retrato, su nombre, su oficio, su experiencia, sus habilidades, su formación, un proyecto destacado y un enlace para escribirle. Se ve como un documento de los años noventa, en letra negra sobre fondo blanco, porque todavía no tiene CSS. Eso no es un problema: es la base sobre la que se va a construir todo lo demás, y se puede leer completa.

> **Laboratorio interactivo: Editor en vivo: escribe HTML a la izquierda y mira la página a la derecha**
>
> El código de la página de inicio de Rocío, listo para editar. Cambia su nombre por el tuyo, agrega una habilidad, convierte la lista de habilidades en lista ordenada o cambia la ruta de una imagen, y mira la página redibujarse al instante. Los botones hacen algunos cambios por ti: un párrafo nuevo, una habilidad más, la lista ordenada, una imagen sin `alt` o una ruta equivocada. Debajo, la lectura cuenta los títulos, las listas, los enlaces y las imágenes que el navegador encontró, y avisa si falta algo de la estructura mínima o si una imagen no tiene texto alternativo.
>
> El código es el `index.html` de `cap02_tu_primera_pagina`. Las imágenes de Rocío vienen dentro del laboratorio; si cambias su ruta, se rompen igual que en tu carpeta. Los enlaces no se siguen dentro del laboratorio, y las imágenes se ven más chicas para que entre la página.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-lab-1

## Rutas relativas entre archivos

La página de inicio de Rocío pide su retrato así: `src="img/rocio-400.jpg"`. Esa dirección no dice en qué computador ni en qué disco está la foto. Dice cómo llegar a ella desde donde está la página.

> **Imagínalo así.** Si alguien te pregunta en tu casa dónde está la cocina, no le das la dirección de la casa con el país y la ciudad. Le dices «al fondo del pasillo, a la derecha». Esa indicación funciona desde donde estás parado. Si la persona estuviera en el segundo piso, le dirías primero «baja la escalera». Una ruta relativa es eso: indicaciones desde aquí.

Una **ruta relativa** (*relative path*) dice dónde está un archivo a partir de la carpeta del archivo que lo pide. Tiene tres piezas:

- Un nombre solo, como `proyectos.html`, significa «en esta misma carpeta».
- Un nombre de carpeta con una barra, como `img/rocio-400.jpg`, significa «entra en la carpeta `img` y busca ahí».
- Dos puntos y una barra, `../`, significan «sube una carpeta». Desde una página guardada en `errores/`, la foto está en `../img/rocio-400.jpg`: sube a la carpeta del capítulo y entra en `img`.

Lo contrario es una **dirección absoluta** (*absolute URL*): la dirección completa, con esquema y dominio, como `https://example.com/foto.jpg`. Funciona desde cualquier lugar, y es la que usas para enlazar a otro sitio. Para los archivos de tu propio sitio conviene la relativa: así la carpeta funciona igual en tu computador, abierta con doble clic, que publicada en internet, porque las ubicaciones de unos archivos respecto de otros no cambian.

*Diagrama: **Rutas relativas.** El árbol de la carpeta `cap02_tu_primera_pagina`, con `index.html`, `proyectos.html`, la carpeta `img` con `rocio-400.jpg` y la carpeta `errores` con `imagen-ruta-equivocada.html`. Tres flechas llegan a `rocio-400.jpg`. Desde `index.html`, verde: `img/rocio-400.jpg`, «entra en img». Desde `errores/imagen-ruta-equivocada.html`, verde: `../img/rocio-400.jpg`, «sube una carpeta y entra en img». Desde la misma página de `errores`, naranja y cortada: `img/rocio-400.jpg`, que busca `errores/img/rocio-400.jpg`, una carpeta que no existe. Abajo, una nota: una ruta que empieza con `/` va a la raíz del disco cuando abres el archivo con doble clic; en este curso, mejor no.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-5))

Hay una tercera forma, que vas a ver en sitios ajenos: la ruta que empieza con una barra, como `/img/rocio-400.jpg`. Significa «desde la raíz del sitio». En un servidor funciona, pero cuando abres la página con doble clic la raíz es la del disco (`C:/` en Windows), y la imagen no aparece. En este curso todas las rutas son relativas.

Dos trampas comunes, para cuando publiques. La primera son las mayúsculas: Windows y macOS no distinguen `Rocio.jpg` de `rocio.jpg`, así que en tu computador todo funciona aunque la ruta no coincida; la mayoría de los servidores, incluido GitHub Pages, sí los distinguen, y la imagen desaparece al publicar. La segunda son los espacios y las tildes en los nombres de archivo: funcionan, pero viajan codificados (`%20`, `%C3%AD`) y se rompen con facilidad. Por eso los archivos del curso se llaman como se llaman: minúsculas, sin tildes y con guiones.

## Las herramientas del desarrollador: Elementos, Consola y Red, el taller que se usa en todo el curso

Ya escribiste HTML y lo abriste en el navegador. Ahora falta lo más útil: ver lo que el navegador hizo con él.

> **Imagínalo así.** Un mecánico no arregla un auto mirándolo desde la vereda. Levanta el capó, conecta un aparato que le dice qué sensor falla y prueba cada pieza en el taller. Las herramientas del desarrollador son ese capó abierto: dejan ver por dentro cualquier página, la tuya o la de un diario, sin romper nada.

Todos los navegadores de escritorio traen un juego de **herramientas para desarrolladores** (*developer tools*, o *DevTools*). En Chrome y Edge se abren con F12, con Ctrl+Mayús+I en Windows y Linux, con Cmd+Option+I en macOS, o con clic derecho sobre cualquier parte de la página › Inspeccionar. Aparecen como un panel al costado o abajo, con varias pestañas. Este curso las nombra como las muestra Chrome en español, con el inglés la primera vez. En Firefox se abren igual y son casi las mismas, con otros nombres: la pestaña Elementos se llama Inspector. En Safari, primero hay que activar en los ajustes avanzados la opción de mostrar las funciones para desarrolladores web.

Vas a usar tres pestañas desde ahora, y otras más adelante.

**Elementos** (*Elements*) muestra el árbol del DOM: lo que el navegador entendió de tu HTML, no el archivo que escribiste. Cada elemento se puede abrir y cerrar con su triángulo, y al pasar el ratón por encima se ilumina en la página. Al costado está el panel **Estilos** (*Styles*), con las reglas de CSS que se aplican al elemento elegido; lo vas a usar desde el capítulo 4. En Elementos puedes cambiar un texto, un atributo o un color y ver el resultado al instante. Esos cambios viven solo en la memoria de tu navegador: no tocan el archivo ni el servidor, y desaparecen al recargar.

**Consola** (*Console*) es donde el navegador avisa lo que salió mal: una imagen que no encontró, un archivo que no pudo cargar, un error de JavaScript. Los errores aparecen en rojo y las advertencias en amarillo. También se puede escribir en ella, pero este curso no lo necesita.

**Red** (*Network*) es la que usaste en el capítulo 1: cada archivo que la página pidió, con su código de estado, su tipo, su peso y su tiempo. Si una imagen no aparece, la Red la muestra en rojo.

Hay una cuarta herramienta, más vieja que todas: **ver el código fuente** (*view source*), con Ctrl+U (en macOS, Cmd+Option+U) o clic derecho › Ver código fuente de la página. Muestra el archivo tal como llegó, letra por letra. La diferencia con Elementos es justamente la del capítulo 1: el código fuente es lo que mandó el servidor; Elementos es el árbol que armó el navegador. Casi siempre coinciden. Cuando no, hay un error en el HTML.

*Diagrama: **El taller: tres pestañas y una pregunta para cada una.** Una ventana de navegador con la página de Rocío a la izquierda y las herramientas a la derecha. Tres recuadros, uno por pestaña. Elementos: «¿qué entendió el navegador?», con un trozo del árbol y el panel Estilos. Consola: «¿qué salió mal?», con una línea roja que termina en `ERR_FILE_NOT_FOUND`. Red: «¿qué archivos se pidieron y cuánto tardaron?», con tres filas, el HTML y dos imágenes. Aparte, un cuarto recuadro: ver el código fuente (Ctrl+U), «¿qué llegó, letra por letra?», y debajo, la pista de que algo falla: el código fuente no coincide con Elementos. Abajo a la derecha, un aviso: lo que cambias en las herramientas desaparece al recargar.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html#02-diagrama-6))

### Práctica (en el navegador): Cambia un titular en el panel Elementos

Vas a inspeccionar el titular de un sitio de noticias, cambiar su texto y su color en vivo y recargar. No modificas nada del sitio: todo pasa en tu navegador. Usa la portada de un diario que leas.

1. Haz clic derecho sobre el titular principal y elige **Inspeccionar**. Se abren las herramientas con el elemento del titular marcado en **Elementos**.
2. Mira qué etiqueta tiene: muchas veces es un `h1`, un `h2` o un `h3` con un enlace `a` adentro.
3. Haz doble clic sobre el texto del titular dentro de Elementos (no en la página), escribe otro y aprieta Enter.
4. Con el elemento elegido, busca en el panel **Estilos** el primer recuadro, `element.style`. Haz clic dentro de sus llaves, escribe `color: red` y aprieta Enter.
5. Toma una captura si quieres y recarga la página con F5.

**Qué observar:** el titular cambia en la página en el momento, con tu texto y en rojo, y al recargar vuelve a ser el original. Los cambios solo existían en la copia de la página que armó tu navegador, en su memoria: el archivo del servidor nunca se tocó. Por eso una captura de una página «editada» no prueba nada, y por eso las herramientas sirven para probar cambios en tu página antes de escribirlos en el archivo.

### Práctica (en el navegador): El código fuente frente al panel Elementos, con una etiqueta mal cerrada

Vas a comparar el HTML que llegó con el árbol que armó el navegador, en una página de la carpeta del capítulo con un error a propósito: al enlace «Escríbeme para un encargo» le falta su `</a>`.

1. En la carpeta `cap02_tu_primera_pagina`, entra en `errores` y abre `etiqueta-mal-cerrada.html` con doble clic. Mira la página: desde «Experiencia» hacia abajo, ¿de qué color está el texto?
2. Abre el código fuente con Ctrl+U (en macOS, Cmd+Option+U). Busca con Ctrl+F (en macOS, Cmd+F) el texto `contacto.html` y anota cuántas veces aparece.
3. Vuelve a la página, abre las herramientas con F12 y elige **Elementos**. Haz clic en cualquier parte del árbol y busca otra vez `contacto.html` con Ctrl+F (en macOS, Cmd+F). Anota cuántas veces aparece.
4. En Elementos, abre el `<a href="../contacto.html">` que quedó justo después del párrafo «Escríbeme para un encargo» y mira qué contiene.
5. Abre el archivo en tu editor, agrega el `</a>` que falta antes del `</p>`, guarda y recarga.

**Qué observar:** el código fuente tiene `contacto.html` 2 veces (el menú y el enlace roto); el árbol de Elementos, 4. El navegador cerró el enlace al llegar al `</p>` y, para respetar lo que dice la especificación, abrió una copia del mismo enlace que envuelve todo lo que sigue: «Experiencia», la lista de trabajos, las habilidades, la formación y la imagen del proyecto destacado. Por eso todo eso sale azul y subrayado, y es un enlace a la página de contacto. La cuarta copia aparece dentro del último párrafo. Con el `</a>` en su lugar, los dos conteos vuelven a 2 y la página se ve bien. Es el mismo caso y son las mismas cifras del laboratorio de la sección «Etiquetas, atributos y anidamiento».

### Práctica (en el navegador): Lee el aviso de la Consola y corrige una ruta equivocada

Vas a abrir una página a la que le falta el retrato, leer qué dice la Consola y corregir la ruta en el editor.

1. En la carpeta `errores`, abre `imagen-ruta-equivocada.html` con doble clic. Arriba, donde debería estar el retrato, aparece solo el texto «Retrato de Rocío Andrade» (o un ícono de imagen rota).
2. Abre las herramientas con F12 y elige **Consola**. Lee la línea roja: cuál es la dirección completa del archivo que el navegador buscó.
3. Elige **Red** y recarga con F5. Busca la fila de `rocio-400.jpg` y mira su estado.
4. Abre el archivo en tu editor y busca la etiqueta `<img>` del retrato: su `src` dice `img/rocio-400.jpg`. Cámbialo por `../img/rocio-400.jpg`, guarda y recarga.

**Qué observar:** la Consola dice que no pudo cargar el recurso, con el error `net::ERR_FILE_NOT_FOUND`, y muestra la dirección que buscó: termina en `errores/img/rocio-400.jpg`. El navegador hizo exactamente lo que decía la ruta, desde la carpeta de la página: entrar en una carpeta `img` dentro de `errores`, que no existe. En la Red, la fila aparece en rojo. Con `../` delante, la ruta sube una carpeta y el retrato aparece. Si la página estuviera publicada, el error sería un `404` en lugar de `ERR_FILE_NOT_FOUND`: el mismo problema, dicho por un servidor.

## La página personal: el proyecto que crece en todo el curso

Ya tienes la primera versión de la página de Rocío, y la herramienta para mirarla por dentro. Ahora toca la tuya.

> **Imagínalo así.** Una casa se construye por etapas: primero los cimientos y las paredes, después las ventanas, la pintura, los muebles y, al final, la dirección en el buzón para que lleguen las cartas. En cada etapa la casa está entera y se puede habitar; solo le falta lo que viene después. Tu página crece igual, un capítulo a la vez.

**Rocío Andrade** es el ejemplo de todo el curso: una ilustradora y diseñadora gráfica de Medellín, inventada para estas páginas. Su sitio tiene tres páginas. **Inicio** (`index.html`) es su currículo: retrato, oficio, experiencia, habilidades, formación y un proyecto destacado. **Proyectos** (`proyectos.html`) muestra tres encargos: «Cuentos del río», un libro infantil de 2024; «Mercado de flores», un cartel de 2025, y «El café de la esquina», una identidad de marca de 2025. **Contacto** (`contacto.html`) por ahora tiene un enlace de correo; en el capítulo 9 va a tener un formulario.

La idea es que hagas la tuya mientras lees. Copia la carpeta `cap02_tu_primera_pagina` con otro nombre, por ejemplo `mi-pagina`, y cambia los datos de Rocío por los tuyos: tu nombre en el `title` y en el `h1`, tu oficio, tu experiencia, tus habilidades, tu correo. Si no tienes una foto a mano, deja la de Rocío por ahora. No hace falta que tu página tenga lo mismo que la suya: si eres contadora, tus proyectos serán otros; si estás buscando tu primer trabajo, quizás tu experiencia sean cursos y voluntariados.

Cada capítulo agrega algo a la página, y el proyecto descargable trae una carpeta por capítulo con el sitio completo tal como queda al terminarlo. Así puedes comparar dos carpetas seguidas y ver exactamente qué cambió:

| Capítulo | Qué gana tu página |
|---|---|
| 2. Tu primera página | El contenido en HTML: títulos, párrafos, listas, enlaces e imágenes, sin estilos |
| 3. HTML semántico | Las regiones (cabecera, navegación, contenido principal, pie) y las etiquetas que dicen qué es cada cosa |
| 4. Cascada y caja | La primera hoja de estilos: márgenes, anchos y botones |
| 5. Texto, color e imágenes | Colores, fuentes, tema oscuro e imágenes livianas |
| 6. Flexbox y Grid | El menú en una fila, las tarjetas de proyectos y la línea de tiempo |
| 7. Diseño adaptable | Que se vea bien en el teléfono y en una pantalla grande |
| 8. Accesibilidad | Contraste, foco visible, textos alternativos que describen |
| 9. Formularios | El formulario de contacto, con validación del navegador |
| 10. Publicar | Tu página en internet, gratis, con su propia dirección |
| 11. Buscadores y redes | Que Google la encuentre y se vea bien al compartirla |

La forma de trabajar es siempre la misma, y es el patrón de este capítulo: escribir un poco, guardar, recargar y mirar. No escribas toda la página de corrido para verla al final. Agrega un elemento, recarga, mira la página y, si algo no se ve como esperabas, abre las herramientas. Los errores son más fáciles de encontrar cuando acabas de cometerlos.

> **En la práctica.** **«Edité la página y no cambia nada»**. Es la frase más repetida por quien empieza, y casi siempre tiene una de cuatro causas. La primera: el archivo no se guardó (muchos editores marcan con un punto la pestaña de un archivo sin guardar). La segunda: estás editando un archivo y mirando otro, por ejemplo la copia de la carpeta de descargas; la barra de direcciones dice qué archivo muestra el navegador, y la ruta tiene que coincidir con la del editor. La tercera: el navegador muestra una copia guardada; recargar sin caché, con Ctrl+Mayús+R (en macOS, Cmd+Mayús+R), lo resuelve. La cuarta: el cambio está, pero un error de anidamiento lo deja donde no lo buscas, y Elementos lo muestra. Revisarlas en ese orden ahorra mucho tiempo, también el día que trabajes con un equipo de sistemas.

## Lo que te llevas

**Escribir un poco, recargar y mirar.** Una página es un archivo de texto plano que termina en `.html`, escrito con un editor y guardado en la carpeta del proyecto junto con sus imágenes. HTML envuelve el contenido en etiquetas, con atributos que agregan datos, y las etiquetas se anidan sin cruzarse: lo último que se abre es lo primero que se cierra. Si te equivocas, el navegador corrige el árbol a su manera, que puede no ser la tuya. Toda página tiene la misma estructura: `doctype`, `html` con su `lang`, un `head` con `meta charset` y `title`, y un `body` con lo que se ve. Cinco elementos alcanzan para un currículo completo: títulos, párrafos, listas, enlaces e imágenes con su `alt`. Los archivos se buscan entre sí con rutas relativas, y `../` sube una carpeta. Las herramientas del desarrollador son el taller del curso: Elementos muestra lo que el navegador entendió, Consola avisa qué salió mal, Red muestra qué archivos se pidieron, y el código fuente, lo que llegó. En el capítulo siguiente, cada parte de tu página recibe la etiqueta que dice qué es.

## Pruébate

### Pruébate

- **¿Por qué no sirve escribir una página en Word y guardarla?**
  Respuesta: Porque un procesador de textos guarda, junto con las palabras, su propio formato invisible. El navegador necesita texto plano, que es lo que guarda un editor de texto.
- **En `<a href="proyectos.html">Proyectos</a>`, ¿cuál es el atributo, cuál su valor y cuál el contenido?**
  Respuesta: El atributo es `href`, su valor es `proyectos.html` y el contenido es «Proyectos», el texto que se ve y se toca.
- **¿Qué pasa si una página no tiene `<!doctype html>`?**
  Respuesta: El navegador entra en el modo de compatibilidad, que imita los errores de los navegadores viejos, y la página puede verse distinta. Con la declaración, usa el modo estándar.
- **Una página en la carpeta `errores/` quiere mostrar `img/rocio-400.jpg`, que está en la carpeta de arriba. ¿Qué ruta debe usar?**
  Respuesta: `../img/rocio-400.jpg`: los `../` suben una carpeta y luego se entra en `img`.
- **Cambias el texto de un titular en el panel Elementos y recargas. ¿Por qué vuelve el original?**
  Respuesta: Porque el cambio se hizo en el árbol que el navegador tenía en memoria, no en el archivo ni en el servidor. Al recargar, el navegador pide el archivo de nuevo y arma el árbol desde cero.
- **¿Qué diferencia hay entre ver el código fuente y mirar el panel Elementos?**
  Respuesta: El código fuente muestra el archivo tal como llegó; Elementos muestra el árbol del DOM que armó el navegador. Si el HTML tiene errores, los dos no coinciden.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Unicode y en qué se diferencia de UTF-8?
   Pista: busca «Unicode vs UTF-8» y «puntos de código».
2. ¿Por qué existen los encabezados `h4`, `h5` y `h6` si casi nunca se usan?
   Pista: busca la historia de los encabezados en las primeras versiones de HTML.
3. ¿Qué hace el atributo `target="_blank"` en un enlace y por qué muchas guías recomiendan usarlo poco?
   Pista: busca «target blank accesibilidad».
4. ¿Qué otros esquemas, además de `mailto:`, puede llevar un enlace?
   Pista: busca «tel: sms: enlaces HTML».
5. ¿Qué es el validador de HTML del W3C y qué errores encuentra en `etiqueta-mal-cerrada.html`?
   Pista: abre validator.w3.org y usa la opción de subir un archivo.

## Para saber más

### Para saber más

- [Sintaxis básica de HTML](https://developer.mozilla.org/es/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax) · la guía de MDN sobre etiquetas, atributos, anidamiento y elementos vacíos, en español
- [Manejo de archivos](https://developer.mozilla.org/es/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files) · cómo organizar la carpeta de un sitio y por qué evitar espacios y mayúsculas en los nombres, en MDN, en español
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/overview) · la documentación oficial de las herramientas del desarrollador de Chrome, con un recorrido por cada pestaña, en inglés
- [HTML Living Standard](https://html.spec.whatwg.org/multipage/) · la especificación de HTML que mantiene el WHATWG, incluida la parte que dice cómo se arregla cada error, en inglés

---

# HTML semántico

*Tu página personal ya tiene títulos, párrafos, listas, enlaces e imágenes. Para quien la mira, se entiende. Para quien la escucha con un lector de pantalla, para un buscador o para la vista de lectura del navegador, todavía es un montón de texto sin forma. En este capítulo le pones a cada parte la etiqueta que dice qué es: la cabecera, el menú, el contenido principal, cada sección con su título, cada trabajo como un artículo, las fechas, la formación y el proyecto destacado. La página se ve casi igual, pero ahora se puede recorrer, resumir y entender sin verla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/03-html-semantico.html.

## Semántica: decir qué es, no cómo se ve

Abre la carpeta `cap02_tu_primera_pagina/` del proyecto y mira `index.html` en el navegador. Ahí está la página de Rocío Andrade: su nombre en grande, su oficio, su experiencia, sus habilidades. Con los ojos, todo se entiende. Pero los ojos hacen un trabajo que no se nota: deducen que el texto grande de arriba es el título, que los tres enlaces juntos son un menú y que «marzo de 2022» es una fecha.

> **Imagínalo así.** Piensa en un formulario de papel para sacar un documento de identidad. Cada casilla tiene un rótulo: «Nombre», «Fecha de nacimiento», «Dirección». La persona que lo recibe no tiene que adivinar qué es cada dato: lo dice el rótulo. Ahora imagina el mismo formulario con las casillas sin rótulo. Los datos son los mismos, pero quien lo lee tiene que suponer que «15/03/1990» es una fecha de nacimiento y no un número de expediente. El HTML semántico es poner el rótulo a cada casilla.

**Semántica** (*semantics*) es la parte del idioma que trata del significado. En HTML, una etiqueta es **semántica** cuando dice qué es su contenido: `h1` dice «este es el título principal», `nav` dice «estos son los enlaces para moverse por el sitio», `time` dice «esto es una fecha». Una etiqueta **sin significado** (*non-semantic*), como `div` o `span`, solo agrupa: no dice nada de lo que hay adentro.

La idea no es nueva. La web nació en 1991 como una red de documentos, y el HTML se pensó desde el principio para marcar su estructura: títulos, párrafos, listas, enlaces (la historia está en [«Aplicaciones web»](https://aaramirez.github.io/aplicaciones-web/01-la-web-de-documentos.html)). Lo que cambió con los años es que la apariencia pasó al CSS, y el HTML quedó libre para hacer una sola cosa: decir qué es cada parte.

Una regla resume el capítulo: **la etiqueta se elige por lo que el contenido es, no por cómo quieres que se vea**. Si quieres un texto grande, eso se pide con CSS (capítulo 5). Si el texto es el título de una sección, va en un encabezado, aunque después lo hagas pequeño.

*Diagrama: **Se ve igual, se lee distinto.** A la izquierda, un trozo de la página de Rocío hecho con `div`; a la derecha, el mismo trozo con etiquetas semánticas (`header`, `h1`, `ul`). En el centro, lo que se ve en la pantalla: idéntico en los dos casos. Abajo, lo que entiende el navegador y le pasa al lector de pantalla. Con `div`, solo grupos genéricos y texto suelto. Con etiquetas semánticas, una cabecera, un encabezado de nivel 1 con el nombre y una lista de cinco elementos. Lee la figura de arriba abajo: el código decide lo de abajo, aunque lo de arriba no cambie.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-1))

En este capítulo, la página de Rocío no cambia de aspecto. Todavía no tiene CSS: se ve con los estilos que el navegador trae de fábrica. Lo que cambia es lo que la página dice de sí misma. La carpeta `cap03_html_semantico/` del proyecto tiene el resultado. Si la comparas con `cap02_tu_primera_pagina/` en un programa que muestre diferencias, verás solo etiquetas nuevas: el texto es el mismo.

## La jerarquía de encabezados, de `h1` a `h6`

Un libro tiene título, capítulos, secciones y subsecciones. El índice del principio los muestra con sangrías: lo que cuelga de un capítulo va más adentro. Los **encabezados** (*headings*) de HTML son ese índice. Hay seis niveles: `h1` es el más alto y `h6` el más bajo.

La página de inicio de Rocío tiene ocho encabezados:

```
<h1>Rocío Andrade</h1>
  <h2>Experiencia</h2>
    <h3>Ilustradora independiente</h3>
    <h3>Diseñadora gráfica en un estudio de diseño</h3>
    <h3>Asistente de ilustración en una editorial</h3>
  <h2>Habilidades</h2>
  <h2>Formación</h2>
  <h2>Un proyecto destacado</h2>
```

La sangría de este fragmento es solo para que veas la jerarquía: en el archivo, cada encabezado está en su lugar, entre los párrafos y las listas. Tres reglas sencillas lo ordenan:

- **Un solo `h1` por página.** Es el título: dice de qué trata la página. En el inicio es el nombre de Rocío; en `proyectos.html`, «Proyectos»; en `contacto.html`, «Contacto».
- **Se baja de uno en uno.** Debajo de un `h2` va un `h3`, no un `h4`. Saltarse un nivel es como un índice que pasa del capítulo 2 a la sección 2.1.1: el lector se pregunta dónde está la 2.1.
- **El nivel lo decide la jerarquía, no el tamaño.** Si un `h3` te parece demasiado grande, lo achicas con CSS. No lo cambias por un `h5`.

*Diagrama: **La jerarquía de encabezados de la página de inicio.** A la izquierda, el índice de la página como un árbol: el `h1` «Rocío Andrade» arriba, de él cuelgan cuatro `h2` y, de «Experiencia», los tres `h3`, uno por trabajo. Cada nivel tiene su color. A la derecha, las reglas en cuatro líneas y un ejemplo de lo que no conviene: un `h2` seguido de un `h4`, marcado en naranja, porque quien recorre la lista de títulos cree que se perdió una sección.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-2))

¿Por qué importa tanto? Porque los encabezados son la forma más usada de recorrer una página sin verla. La encuesta a usuarios de lectores de pantalla que hace WebAIM, una organización sin fines de lucro de la Universidad Estatal de Utah, lo preguntó en su décima edición (diciembre de 2023 a enero de 2024, 1.539 respuestas). Ante una página larga, el 71,6 % de las personas empieza saltando de encabezado en encabezado. Y el 88,8 % dijo que los niveles de los encabezados le resultan muy o algo útiles. Un lector de pantalla tiene una tecla para ir al siguiente encabezado (en NVDA y JAWS, la letra H) y otra para mostrar la lista completa, con sus niveles. Esa lista es el índice de la página.

Durante años, la especificación de HTML describió un «algoritmo de esquema» que iba a calcular los niveles solos según cuántas `section` hubiera alrededor de cada título. Ningún navegador lo implementó y se retiró de la especificación. La conclusión práctica es la de este capítulo: **el nivel que escribes es el nivel que vale**.

> **Laboratorio interactivo: El esquema del documento: mueve los encabezados y mira cómo cambia el índice**
>
> Los ocho encabezados de la página de inicio de Rocío, cada uno con su nivel. Cambia el nivel de cualquiera o muévelo con las flechas, o elige uno de los ejemplos (elegidos por el tamaño, sin `h1`, todos `h2`). A la derecha aparece el índice que arma un lector de pantalla, con los saltos y los títulos que quedan colgando marcados en naranja. Abajo, la página sin CSS: fíjate en que el tamaño cambia con el nivel, y en que eso no es razón para elegirlo.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-lab-2

### Práctica (en el navegador): El esquema de un sitio conocido, de `h1` a `h3`

Vas a buscar los encabezados de un artículo de Wikipedia con el panel Elementos (*Elements*) y a escribir su índice en un papel. Solo miras: nada de lo que hagas en las DevTools cambia el sitio.

1. Abre `https://es.wikipedia.org/wiki/World_Wide_Web` en Chrome o Edge y abre las DevTools con F12 (en macOS, Cmd+Opción+I). Ve al panel Elementos.
2. Con el foco en el árbol de Elementos, pulsa Ctrl+F (en macOS, Cmd+F). Se abre una caja de búsqueda que acepta texto y también selectores de CSS. Escribe `h1, h2, h3` y pulsa Enter varias veces: cada Enter salta al siguiente encabezado y lo resalta en la página.
3. Anota cada uno con su nivel, con sangría: el `h1` sin sangría, los `h2` un poco adentro y los `h3` más adentro.
4. Compara tu lista con la tabla de contenido que Wikipedia muestra al costado del artículo.

**Qué observar:** hay un solo `h1`, el título del artículo, «World Wide Web». Cada sección es un `h2` y algunas tienen `h3` adentro (por ejemplo, «Navegadores web» y «Servidores web» dentro de «Tecnologías web»). Antes del `h1` aparece un `h2` «Contenidos»: es el título de la tabla de contenido, que en el HTML va antes del artículo. Tu índice y la tabla de contenido coinciden porque Wikipedia la arma con los mismos encabezados. El artículo puede cambiar con el tiempo: lo que importa es la forma del índice, no los títulos exactos.

## Las regiones: `header`, `nav`, `main`, `article`, `section`, `aside` y `footer`

Los encabezados ordenan el contenido como un índice. Las **regiones** (*landmarks*, literalmente «puntos de referencia») lo ordenan como el plano de una casa: aquí la entrada, aquí la sala, aquí la cocina. HTML tiene siete etiquetas para eso, y la página de Rocío usa seis.

- **`header`**, la **cabecera**: lo que va arriba e identifica al sitio. En la página de Rocío, su nombre como enlace al inicio y el menú.
- **`nav`**, la **navegación**: un grupo de enlaces para moverse por el sitio. Su menú con Inicio, Proyectos y Contacto. No todo grupo de enlaces es un `nav`: solo los bloques principales de navegación.
- **`main`**, el **contenido principal**: lo que hace única a esta página. Va **una sola vez** por página y no va dentro de `header`, `nav`, `article`, `aside` ni `footer`.
- **`section`**, una **sección**: una parte del contenido con un tema y, casi siempre, su propio título. En el inicio de Rocío son la presentación, «Experiencia», «Habilidades», «Formación» y «Un proyecto destacado».
- **`article`**, un **artículo**: un contenido completo en sí mismo, que se entendería si lo sacaras de la página y lo publicaras aparte. Cada trabajo de la experiencia de Rocío es un `article`, y también cada tarjeta de `proyectos.html`. Una entrada de blog, un comentario o una noticia son artículos.
- **`aside`**, lo **complementario**: algo relacionado pero al margen, que la página no necesita para entenderse. Un recuadro de «Disponible para encargos», una lista de enlaces relacionados. La página de Rocío no tiene ninguno, y está bien: no se pone una etiqueta para tenerla.
- **`footer`**, el **pie**: los datos finales, como el aviso de derechos o los datos de contacto.

Así queda el esqueleto de la página de inicio (los `…` son el contenido que ya conoces):

```
<body>
  <header>
    <a href="index.html">Rocío Andrade</a>
    <nav>
      <ul>…Inicio, Proyectos, Contacto…</ul>
    </nav>
  </header>
  <main>
    <section>…retrato, h1, oficio y botón…</section>
    <section>
      <h2>Experiencia</h2>
      <ol>
        <li><article><h3>Ilustradora independiente</h3>…</article></li>
        …
      </ol>
    </section>
    …Habilidades, Formación, Un proyecto destacado…
  </main>
  <footer>
    <p>© 2026 Rocío Andrade. Página hecha a mano con HTML y CSS.</p>
  </footer>
</body>
```

Fíjate en un detalle: la experiencia es una **lista ordenada** (`ol`) de artículos. Es una lista porque son varios trabajos del mismo tipo, y es ordenada porque el orden importa: del más reciente al más antiguo.

*Diagrama: **Las regiones de la página de inicio, como el plano de una casa.** Arriba, el `header` con el nombre y, dentro, el `nav` con el menú. En el centro, el `main`, que contiene las secciones: la presentación con el `h1`; «Experiencia» con tres `article`; «Habilidades» y «Formación»; y «Un proyecto destacado» con su `figure`. Abajo, el `footer`. A la derecha, en línea punteada, un `aside` que esta página no usa. Al costado, el rol que recibe cada región en el árbol de accesibilidad del navegador: `banner`, `navigation`, `main`, `contentinfo`. La última línea avisa algo que verás en la práctica: una `section` sin nombre queda como un grupo genérico.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-3))

Dos detalles evitan errores comunes. El primero: `header` y `footer` solo son la cabecera y el pie **del sitio** cuando están directamente en el `body`. Si pones un `header` dentro de un `article`, es la cabecera de ese artículo, no del sitio, y el navegador no lo trata como región. El segundo: una `section` sin nombre accesible no cuenta como región para un lector de pantalla. El navegador la trata como un grupo más. Para que cuente, necesita un nombre, y se lo da el atributo `aria-labelledby`, que apunta a su título. Eso llega en el capítulo 8, [Accesibilidad del marcado](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html). Por ahora, la `section` cumple su otra función: agrupar un tema con su encabezado.

## Énfasis, citas, tablas de datos y figuras

Las regiones y los encabezados son el esqueleto. Dentro del texto, otras etiquetas dicen qué es cada pedazo. No hace falta aprenderlas todas: estas son las que más se usan.

### Énfasis e importancia

- **`em`** marca **énfasis** (*emphasis*): la palabra que dirías con otra entonación. «Me *encanta* la acuarela» no significa lo mismo que «Me encanta la *acuarela*». El navegador la muestra en cursiva.
- **`strong`** marca **importancia** (*strong importance*): lo que no hay que pasar por alto. «Los archivos se entregan en PDF; **no acepto cambios después de la impresión**». El navegador la muestra en negrita.

Las etiquetas viejas `i` y `b` también ponen cursiva y negrita, pero hoy tienen otro uso: `i` es para palabras en otro idioma o términos técnicos, y `b` para resaltar sin dar importancia. Si lo que quieres es solo el estilo, eso es CSS.

### Citas

- **`blockquote`** es una cita larga, en su propio bloque. Si Rocío pusiera la opinión de un cliente, iría ahí, con el autor en un `cite` o en un párrafo debajo.
- **`q`** es una cita corta dentro de una frase. El navegador le agrega las comillas.
- **`cite`** es el título de una obra: un libro, una película, un cartel.

### Fechas: `time`

Para una persona, «marzo de 2022» es una fecha. Para un programa, es texto. La etiqueta **`time`** con el atributo `datetime` da las dos versiones a la vez: la que se lee y la que entiende una máquina, en el formato estándar año-mes-día.

```
<p><time datetime="2022-03">marzo de 2022</time> a hoy</p>
```

En la página de Rocío, cada trabajo tiene sus fechas en `time`, y cada proyecto, su año.

### Pares de nombre y descripción: `dl`

La formación de Rocío son pares: un título y su detalle. Para eso existe la **lista de descripciones** (*description list*, `dl`): cada **término** va en un `dt` y su **descripción** en un `dd`.

```
<dl>
  <dt>Diseño gráfico</dt>
  <dd>Carrera profesional, 2012 a 2017</dd>
  <dt>Ilustración para libros infantiles</dt>
  <dd>Diplomado, 2020</dd>
</dl>
```

### Tablas de datos

Una **tabla** (*table*) es para datos que se leen en filas y columnas, como una hoja de cálculo. No se usa para acomodar cosas en la pantalla: eso es trabajo del CSS (capítulo 6). Si Rocío quisiera mostrar sus proyectos como tabla, sería así:

```
<table>
  <caption>Proyectos recientes</caption>
  <tr><th scope="col">Año</th><th scope="col">Proyecto</th><th scope="col">Tipo</th></tr>
  <tr><td>2024</td><td>Cuentos del río</td><td>Libro infantil</td></tr>
  <tr><td>2025</td><td>Mercado de flores</td><td>Cartel</td></tr>
  <tr><td>2025</td><td>El café de la esquina</td><td>Identidad de marca</td></tr>
</table>
```

El `caption` es el título de la tabla. Los `th` son las celdas de encabezado, y `scope="col"` dice que encabezan una columna. Con eso, un lector de pantalla que llega a la celda «Cartel» puede decir «Tipo, Cartel»: sabe a qué columna pertenece. Rocío prefirió tarjetas con imagen, así que su página no tiene tabla.

### Figuras: `figure` y `figcaption`

Una **figura** (*figure*) es un contenido que se entiende solo y que se podría mover a otro lugar de la página sin romper el texto: una imagen, un gráfico, un fragmento de código. Su **pie de figura** va en **`figcaption`**. El proyecto destacado de Rocío es una figura:

```
<figure>
  <img src="img/cuentos-del-rio-600.jpg" width="600" height="400"
       alt="Portada de «Cuentos del río»">
  <figcaption>«Cuentos del río», libro infantil de 32 páginas (2024).
    <a href="proyectos.html">Ver todos los proyectos</a>.</figcaption>
</figure>
```

El `alt` y el `figcaption` no se repiten: el `alt` reemplaza a la imagen para quien no la ve, y el pie la comenta para todos. Cómo escribir un buen `alt` es tema del capítulo 8.

## Quién lee la semántica: lectores de pantalla, buscadores y vistas de lectura

Hasta aquí, la página de Rocío se ve igual que en el capítulo 2. ¿Quién nota la diferencia? Por lo menos cuatro lectores que no miran la pantalla como tú.

*Diagrama: **Quién lee la semántica.** A la izquierda, el HTML de la página. El navegador lo convierte en el DOM, el árbol de elementos que ya viste en el capítulo 1. Del DOM salen tres caminos. Arriba, el árbol de accesibilidad, con el rol y el nombre de cada parte, que llega al lector de pantalla y se convierte en voz. En el medio, el rastreador de un buscador, que descarga el mismo HTML, sigue sus enlaces y usa los títulos y las regiones para entender la página. Abajo, la vista de lectura del navegador, que se queda con el contenido principal y deja fuera el menú y el pie. Al pie, el cuarto lector: tú, dentro de seis meses, buscando una parte en el archivo.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-4))

### El lector de pantalla y el árbol de accesibilidad

Un **lector de pantalla** (*screen reader*) es un programa que lee en voz alta, o en una línea braille, lo que hay en la pantalla. Lo usan sobre todo personas ciegas o con poca visión. Windows trae Narrador, macOS e iOS traen VoiceOver, Android trae TalkBack, y hay otros gratuitos o de pago, como NVDA y JAWS.

El lector no mira los píxeles. El navegador arma, a partir del HTML, un **árbol de accesibilidad** (*accessibility tree*): una versión simplificada de la página donde cada parte tiene un **rol** (*role*), que dice qué es (encabezado, enlace, lista, navegación), y un **nombre accesible** (*accessible name*), el texto que la identifica («Proyectos», «Retrato de Rocío Andrade»). El navegador le entrega ese árbol al sistema operativo, y el lector de pantalla lo recorre. Las reglas que dicen qué rol recibe cada etiqueta están en una especificación del W3C, HTML-AAM (*HTML Accessibility API Mappings*). Un `nav` recibe el rol `navigation`; un `h2`, el rol `heading` con nivel 2; un `div`, el rol `generic`, que no dice nada.

Con ese árbol, la persona no tiene que escuchar la página entera. Pide la lista de encabezados, salta a la navegación o al contenido principal, o recorre los enlaces. Con una página hecha solo de `div`, el árbol queda lleno de grupos genéricos y ninguno de esos atajos funciona.

> **Laboratorio interactivo: El mismo contenido con `div` y con etiquetas semánticas, leído por un lector de pantalla simulado**
>
> La página de inicio de Rocío en sus dos versiones: la de `errores/todo-con-div.html` y la de `index.html`. Elige una y recórrela con los botones, como si fueran las teclas de un lector: «Siguiente», «Siguiente encabezado», «Siguiente región» y «Lista de encabezados». A la izquierda ves el árbol de accesibilidad (rol y nombre) con el punto donde estás; a la derecha, lo que diría el lector. Si tu navegador tiene voz, marca la casilla y escúchalo. Es una simulación: cada lector real usa sus propias palabras.
>
> Lector de pantalla **simulado**: lee el árbol de accesibilidad (rol y nombre) que el navegador arma con el HTML de la página de inicio de Rocío, en la carpeta `cap03_html_semantico/`. Un lector real (NVDA, JAWS, Narrador, VoiceOver, TalkBack) lo dice con sus propias palabras.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-lab-1

*Diagrama: **El árbol de accesibilidad de las dos versiones, tal como lo arma Chrome.** Dos columnas con la salida real de Chrome, medida en esta máquina y recortada (sin textos sueltos ni nodos ignorados). A la izquierda, `errores/todo-con-div.html`: enlaces, dos imágenes y una fila larga de nodos `generic`, sin una sola región, encabezado ni lista. A la derecha, `index.html` del capítulo 3: `banner` con la navegación y su lista, `main` con ocho encabezados, listas y artículos, y `contentinfo` al final. Al pie, la nota sobre las `section` sin nombre, que aparecen como `generic`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-5))

### Práctica (en el navegador): El árbol de accesibilidad de tu página: rol y nombre de cada región

Vas a mirar, en las DevTools, el rol y el nombre que el navegador le da a cada parte de la página de Rocío, en sus dos versiones. Necesitas el proyecto descargado de `https://aaramirez.github.io/paginas-web/pagina-personal.zip` y descomprimido, y Chrome o Edge.

1. Abre `cap03_html_semantico/index.html` con doble clic y abre las DevTools con F12. En el panel Elementos, haz clic en la etiqueta `<nav>` del árbol.
2. En la barra lateral del panel (donde está la pestaña Estilos), busca la pestaña Accesibilidad (*Accessibility*). Si no la ves, está detrás del botón ». Mira las propiedades calculadas (*Computed Properties*): el rol (*Role*) y el nombre (*Name*).
3. Haz lo mismo con `<header>`, `<main>`, `<footer>`, un `<h2>`, un `<article>` y una `<section>`. Anota el rol de cada una.
4. Abre `cap03_html_semantico/errores/todo-con-div.html` y repite con `<div class="menu">` y con `<div class="titulo-2">`.
5. Opcional: en la pestaña Accesibilidad, activa el interruptor que muestra el árbol de accesibilidad completo (*Show accessibility tree*; en algunas versiones, *Enable full-page accessibility tree*). El panel Elementos cambia el árbol del DOM por el de accesibilidad, y puedes compararlo con la figura de arriba.

**Qué observar:** un `div` no tiene rol (aparece como `generic`) y un `nav` sí (`navigation`). El `header` recibe el rol `banner`, el `main` el rol `main` y el `footer` el rol `contentinfo`. Un `h2` aparece como `heading` con su nivel, y el `article`, como `article`. La sorpresa es la `section`: aparece como `generic`, porque todavía no tiene nombre. En la versión con `div`, el menú y los títulos son `generic` y sin nombre, aunque en la pantalla se vean igual. Los nombres de las pestañas pueden cambiar un poco entre versiones de Chrome; en Firefox, el árbol está en su propio panel, Accesibilidad.

### Los buscadores

Un buscador como Google o Bing manda un programa, el **rastreador** (*crawler*), que descarga tu HTML, lo lee y sigue sus enlaces para encontrar más páginas. El rastreador no ve tu página como tú: lee el código. Por eso le sirve que el título de la página esté en un `h1`, que el contenido principal esté en `main` y que los enlaces sean enlaces de verdad. La guía de Google para quienes publican sitios lo dice sin rodeos: Google solo puede seguir con seguridad los enlaces que son un elemento `a` con un atributo `href`. Un texto con aspecto de enlace, hecho con un `span`, para Google no lleva a ninguna parte.

La semántica no es un truco para salir primero en los resultados. Es lo que permite que el buscador entienda de qué trata la página y cómo está organizada. Lo demás (el título, la descripción, la tarjeta que aparece al compartir) llega en el capítulo 11.

### La vista de lectura

Firefox, Safari, Edge y Chrome tienen una **vista de lectura** (*reader view*) que muestra solo el texto principal de una página, sin menús, anuncios ni barras laterales, con letra cómoda. Para saber qué es «el texto principal», el navegador adivina con reglas: la de Firefox es un programa de código abierto, Readability, que puntúa cada bloque según su contenido y sus etiquetas. Un `main` o un `article` con sus encabezados le facilitan el trabajo; una página de `div` lo obliga a adivinar, y a veces adivina mal. Los mismos principios usan las aplicaciones de «leer después», los relojes inteligentes y los asistentes que leen una página en voz alta.

### Tú, dentro de seis meses

El cuarto lector eres tú, o quien mantenga la página después. Buscar `<footer>` en un archivo de 300 líneas toma un segundo. Encontrar cuál de los veinte `</div>` cierra el pie, no. Las etiquetas semánticas son también comentarios que el navegador entiende.

## `div` y `span`: cuándo sí

Después de todo esto, parece que `div` y `span` son el enemigo. No lo son. Son las etiquetas correctas cuando **no hay ninguna otra que diga qué es el contenido** y solo hace falta agruparlo, casi siempre para darle estilo.

- **`div`** (*division*) agrupa **bloques**: empieza en una línea nueva y ocupa todo el ancho.
- **`span`** agrupa un pedazo **dentro de una línea** de texto, sin cortarla.

La página de Rocío tiene dos `div`, y los dos están bien puestos. Uno envuelve el título, el oficio y el botón de la presentación, para que en el capítulo 6 queden a la derecha del retrato. El otro envuelve «Habilidades» y «Formación», para que en pantallas anchas queden en dos columnas. Ninguno de esos grupos tiene significado propio: no es una sección, ni un artículo, ni una lista. Es un grupo para la maquetación, y para eso existe `div`.

Lo que no conviene es usar `div` donde existe una etiqueta con significado. Un título hecho con `<div class="titulo">` se ve igual que un `h2` si le pones el mismo CSS, pero no aparece en la lista de encabezados. Un menú de `div` no es una navegación. Un botón hecho con un `div` no recibe el foco del teclado (eso es tema del capítulo 8, y de [«Frontend»](https://aaramirez.github.io/frontend/09-accesibilidad.html) cuando el botón es parte de una aplicación). La página `errores/todo-con-div.html` del proyecto es exactamente eso: la página de inicio entera hecha con `div` y `span`. Tiene un pequeño `<style>` que imita los tamaños de los títulos, para que se vea casi igual que la buena. Es la que usaste en el laboratorio y en la práctica.

*Diagrama: **Cómo elegir la etiqueta.** Un árbol de seis preguntas que se lee de arriba abajo. ¿Es el contenido principal? `main`. ¿Son los enlaces para moverse por el sitio? `nav`. ¿Se entiende solo, se podría publicar aparte? `article`. ¿Es un tema con su propio título? `section`. ¿Es complementario? `aside`. ¿Hay una etiqueta que diga qué es, como `p`, `ul`, `figure`, `time` o `blockquote`? Úsala. Si la respuesta a todo es «no» y solo hace falta agrupar para dar estilo, la franja de abajo da la salida: `div` si es un bloque, `span` si va dentro de una línea.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/03-html-semantico.html#03-diagrama-6))

Hay una herramienta más, y conviene saber que existe aunque no se use todavía: **ARIA** (*Accessible Rich Internet Applications*), un conjunto de atributos que agregan o cambian roles y nombres en el árbol de accesibilidad. Su primera regla, escrita por el propio W3C, es no usarla si existe una etiqueta de HTML que ya hace lo que necesitas. Por eso la página de Rocío no tiene ARIA en este capítulo: primero, las etiquetas correctas. Lo justo de ARIA llega en el capítulo 8.

> **En la práctica.** Antes de publicar, muchos equipos pasan su HTML por el validador del W3C, el Nu Html Checker (`validator.w3.org/nu`), que es gratuito y no pide cuenta. Además de los errores de escritura (una etiqueta mal cerrada, un atributo que no existe), tiene una opción para mostrar el esquema de la página: la lista de encabezados con sus niveles, la misma que oye un lector de pantalla. Las extensiones de auditoría, como axe DevTools, y el panel Lighthouse de Chrome revisan también las regiones y el orden de los encabezados. Ninguna herramienta sabe si «Experiencia» es de verdad el tema de la sección: eso lo decides tú al elegir la etiqueta.

## Lo que te llevas

**Elegir la etiqueta por lo que significa el contenido.** HTML no dice cómo se ve una página: dice qué es cada parte. Un solo `h1` con el título, y debajo los `h2` y `h3` en orden, sin saltos, como el índice de un libro. Las regiones dibujan el plano: `header` con el `nav`, un solo `main`, las `section` con su título, los `article` que se entienden solos, el `aside` cuando hay algo al margen y el `footer`. Dentro del texto, `em` y `strong`, las citas, `time` para las fechas, `dl` para los pares de nombre y descripción, las tablas solo para datos y `figure` con su `figcaption`. Con eso, el navegador arma un árbol de accesibilidad con roles y nombres que el lector de pantalla recorre por encabezados y regiones, y el buscador y la vista de lectura entienden la página. `div` y `span` quedan para lo que no tiene significado: agrupar para el estilo. La página de Rocío se ve igual que antes; en el capítulo siguiente empieza a verse distinta, con su primera hoja de estilos.

## Pruébate

### Pruébate

- **¿Por qué el título «Experiencia» va en un `h2` y no en un `h4`, aunque un `h4` se vea del tamaño que quieres?**
  Respuesta: Porque el nivel lo decide la jerarquía: «Experiencia» cuelga directamente del `h1` de la página. El tamaño se cambia con CSS. Con un `h4`, el índice que oye un lector de pantalla saltaría del nivel 1 al 4 y parecería que faltan secciones.
- **¿Qué diferencia hay entre `article` y `section`?**
  Respuesta: Un `article` se entiende solo y se podría publicar aparte (un trabajo de la experiencia, una tarjeta de proyecto, una entrada de blog). Una `section` es una parte de algo mayor, con un tema y su título (la sección «Experiencia» de la página).
- **La página de Rocío tiene un `header` arriba y, si un `article` tuviera su propio `header`, ¿los dos serían la cabecera del sitio?**
  Respuesta: No. Solo el `header` que está directamente en el `body` es la cabecera del sitio y recibe el rol `banner`. El que está dentro de un `article` es la cabecera de ese artículo y no cuenta como región.
- **¿Qué ve un lector de pantalla en un título hecho con `<div class="titulo">`?**
  Respuesta: Un grupo genérico con texto. No aparece en la lista de encabezados ni se puede alcanzar con la tecla de ir al siguiente encabezado, aunque en la pantalla se vea igual que un `h2`.
- **¿Para qué sirve el atributo `datetime` en `<time datetime="2022-03">marzo de 2022</time>`?**
  Respuesta: Da la fecha en un formato estándar que un programa entiende (año y mes), mientras el texto queda escrito como lo lee una persona.
- **¿En qué caso está bien usar un `div`?**
  Respuesta: Cuando solo hace falta agrupar elementos para darles estilo o acomodarlos, y ninguna etiqueta con significado describe ese grupo. Por ejemplo, el `div` que junta «Habilidades» y «Formación» para ponerlas en dos columnas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la Ley de Accesibilidad Europea (*European Accessibility Act*) o la norma equivalente de tu país, y qué sitios obliga a ser accesibles?
   Pista: busca «European Accessibility Act 2025» o «ley de accesibilidad web» con el nombre de tu país.
2. ¿Qué es una línea braille y cómo convierte el texto de la pantalla en puntos que se leen con los dedos?
   Pista: busca «línea braille» o «braille display».
3. ¿Cómo eran las primeras páginas web, antes de que existiera CSS, y qué etiquetas de apariencia, como `font` o `center`, se dejaron de usar?
   Pista: busca «etiquetas HTML obsoletas» o «HTML font center deprecated».
4. ¿Qué son los microdatos y cómo se relacionan con la semántica de las etiquetas?
   Pista: busca «microdata HTML schema.org».
5. ¿Cómo hace un lector de pantalla para pronunciar bien una página en español y no con las reglas del inglés?
   Pista: busca «atributo lang lector de pantalla pronunciación».

## Para saber más

### Para saber más

- [HTML: Sections](https://html.spec.whatwg.org/multipage/sections.html) · la especificación de WHATWG con header, nav, main, section, article, aside, footer y los encabezados, en inglés
- [Semantic HTML](https://web.dev/learn/html/semantic-html) · el capítulo de web.dev sobre etiquetas semánticas y el árbol de accesibilidad, en inglés
- [Headings and sections](https://web.dev/learn/html/headings-and-sections) · web.dev sobre encabezados, secciones y por qué no hay que saltar niveles, en inglés
- [Accessibility features reference](https://developer.chrome.com/docs/devtools/accessibility/reference) · la pestaña Accesibilidad de las DevTools de Chrome y el árbol completo, en inglés
- [Screen Reader User Survey #10](https://webaim.org/projects/screenreadersurvey10/) · la encuesta de WebAIM con las cifras del capítulo, en inglés
- [<time>](https://developer.mozilla.org/es/docs/Web/HTML/Element/time) · la referencia de MDN, con los formatos de datetime

---

# CSS: cascada, especificidad y modelo de caja

*Tu página personal ya dice qué es cada parte; ahora le toca verse como tú quieres. En este capítulo escribes tu primera hoja de estilos, en un archivo aparte que comparten las tres páginas, y aprendes las reglas del juego del CSS: cómo se escribe una regla, a qué elementos apunta cada selector, qué pasa cuando dos reglas piden cosas distintas para el mismo elemento, qué se hereda de padres a hijos y cómo mide el navegador cada caja. Las herramientas del navegador te muestran todo eso en vivo: la regla tachada que perdió, el valor final de cada propiedad y el diagrama de la caja.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html.

## Una regla: selector, propiedad y valor

En el capítulo 3, la página de Rocío Andrade quedó bien escrita: cada parte con su etiqueta. Pero se ve con los estilos que trae el navegador de fábrica: letra con serifa, texto de borde a borde, enlaces azules subrayados. Para cambiar eso está **CSS** (*Cascading Style Sheets*, hojas de estilo en cascada), el lenguaje que dice cómo se ve cada cosa. Håkon Wium Lie lo propuso en octubre de 1994, cuando trabajaba en el CERN, y el W3C publicó la primera versión como recomendación en diciembre de 1996.

> **Imagínalo así.** Piensa en las instrucciones que le dejas a quien pinta tu casa. No le dices «pinta esta pared, y esta otra, y aquella» una por una. Le dices: «todas las paredes de los cuartos, color crema; la puerta de entrada, rojo ladrillo; los marcos de las ventanas, blanco». Cada instrucción tiene tres partes: a qué se aplica, qué cosa cambia y cómo queda. Una regla de CSS es exactamente eso.

Una **regla** (*rule*) de CSS tiene un **selector** (*selector*), que dice a qué elementos se aplica, y entre llaves una o más **declaraciones** (*declarations*). Cada declaración tiene una **propiedad** (*property*), lo que cambia, y un **valor** (*value*), cómo queda, separados por dos puntos y terminados en punto y coma. Esta es la regla del botón de Rocío:

```
.boton {
  display: inline-block;
  padding: 0.75rem 1.25rem;
  border: 0;
  background: #b4472f;
  color: #ffffff;
  font-weight: 600;
  text-decoration: none;
}
```

Se lee así: «a todo elemento con la clase `boton`, ponle un relleno de 0,75 rem arriba y abajo y 1,25 rem a los lados, sin borde, fondo rojizo, letra blanca, seminegrita y sin subrayado». El enlace «Escríbeme para un encargo» tiene esa clase, y se convierte en un botón.

*Diagrama: **Anatomía de una regla.** En el centro, la regla `.boton` con tres de sus declaraciones. A la izquierda, el selector, «a quién»: todo elemento con `class="boton"`. Debajo, la propiedad, «qué cosa»: el fondo, el color, el relleno. A la derecha, el valor, «cómo»: un color, una medida, una palabra. Más abajo, la declaración completa: propiedad, dos puntos, valor y punto y coma. Al pie, el resultado: el enlace convertido en botón.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-1))

Dos detalles de los valores. Los colores van en **hexadecimal**: `#b4472f` son tres pares de cifras, para el rojo, el verde y el azul (el capítulo 5 explica los otros formatos). Las medidas usan unidades: `px` (píxeles) y `rem`, que es el tamaño de la letra base de la página, normalmente 16 píxeles. Así, `0.75rem` son 12 píxeles y `1.25rem`, 20. En CSS el decimal se escribe con punto. El capítulo 7 cuenta por qué `rem` es mejor que `px` para casi todo.

Si el navegador no entiende una declaración (una propiedad mal escrita, un valor que no existe), la ignora y sigue con la siguiente. No hay mensaje de error en la página: simplemente, eso no se aplica. Por eso, cuando un estilo «no funciona», lo primero es mirar si el navegador lo entendió. Las DevTools marcan esas declaraciones con un aviso, como verás en las prácticas.

## Dónde va el CSS: en línea, en `style` o en un archivo aparte

Hay tres lugares donde se puede escribir CSS. Los tres funcionan, pero no valen lo mismo.

1. **En línea** (*inline*), con el atributo `style` dentro de la etiqueta: `<a style="color: #ffffff">`. Afecta solo a ese elemento. Hay que repetirlo en cada etiqueta, mezcla la apariencia con el contenido y, como verás en la cascada, le gana a casi todo, así que después cuesta cambiarlo.
2. **En un elemento `style`** dentro del `head`. Afecta a toda esa página, pero solo a esa. Si tienes tres páginas, lo copias tres veces, y cada cambio, tres veces.
3. **En un archivo aparte**, con extensión `.css`, enlazado desde cada página con un elemento `link` en el `head`. Un solo archivo para todo el sitio.

La página de Rocío usa el tercero. La carpeta `cap04_css_cascada_y_caja/` del proyecto tiene una carpeta nueva, `css/`, con el archivo `estilos.css`, y las tres páginas lo enlazan con la misma línea:

```
<link rel="stylesheet" href="css/estilos.css">
```

El atributo `rel="stylesheet"` dice que el archivo es una hoja de estilos, y `href` es la ruta relativa, como las de las imágenes del capítulo 2. Un archivo aparte tiene tres ventajas: un cambio llega a todas las páginas, el HTML queda limpio, y el navegador lo descarga una vez y lo guarda en su **caché** (*cache*), la memoria donde guarda archivos para no volver a pedirlos. Al pasar del inicio a Proyectos, la hoja de estilos ya está.

*Diagrama: **Tres lugares para el CSS.** Arriba, tres recuadros con su código: en línea, con `style` en la etiqueta, que afecta a un solo elemento; en un elemento `style` dentro del `head`, que afecta a una página; y en un archivo aparte enlazado con `link`, el que usa Rocío. Abajo, el archivo `css/estilos.css` en el centro, con flechas desde `index.html`, `proyectos.html` y `contacto.html`: un solo cambio llega a las tres, y el navegador lo descarga una vez.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-2))

Las etiquetas del HTML de este capítulo no cambian de estructura. Lo que reciben son **clases**: el atributo `class`, con un nombre que tú eliges y que el CSS usa para encontrarlas. El `header` ahora es `<header class="cabecera">`, el menú es `<ul class="menu">`, las habilidades son `<ul class="etiquetas">` y el botón es `<a class="boton">`. Los nombres describen qué es cada cosa, no cómo se ve: `boton` y no `rojo`, porque si un día el botón es verde, el nombre sigue siendo verdad.

## Selectores: de tipo, de clase, de id, de atributo, combinadores y pseudoclases

El selector es la mitad de una regla: dice a quién se aplica. Hay muchos tipos, pero con estos seis se escribe casi cualquier página.

- **De tipo** (*type selector*): el nombre de la etiqueta. `a` apunta a todos los enlaces; `body`, al cuerpo de la página. En la hoja de Rocío, `a { color: #b4472f; }` pone todos los enlaces en su color de acento.
- **De clase** (*class selector*): un punto y el nombre de la clase. `.boton` apunta a todo elemento con `class="boton"`. Un elemento puede tener varias clases separadas por espacios (`class="boton grande"`) y una clase puede estar en muchos elementos. Es el selector que más vas a usar.
- **De id** (*ID selector*): un numeral y el valor del atributo `id`. `#contenido` apunta al único elemento con `id="contenido"`. Un `id` no se repite en una página. Sirve para enlaces internos (el capítulo 8 lo usa para «Saltar al contenido»), pero para dar estilo conviene evitarlo, por una razón que verás en la cascada.
- **De atributo** (*attribute selector*): entre corchetes. `[href]` apunta a los elementos que tienen un `href`; `a[href^="mailto:"]`, a los enlaces que empiezan con `mailto:`. El capítulo 8 usa uno para marcar la página actual del menú.
- **Combinadores** (*combinators*): unen dos selectores para decir dónde está uno respecto del otro. El más usado es el espacio, el **combinador descendiente**: `.etiquetas li` apunta a los `li` que están dentro de algo con la clase `etiquetas`, y no a los demás `li` de la página. Hay otros, como `>` (hijo directo) y `+` (el hermano que viene justo después).
- **Pseudoclases** (*pseudo-classes*): dos puntos y una palabra que describe un estado o una posición. `.boton:hover` apunta al botón cuando el ratón está encima; `li:first-child`, al primer `li` de su lista. En la hoja de Rocío, el botón se oscurece al pasar el ratón:

```
.boton:hover { background: #8f3824; }
```

Hay además **pseudoelementos** (*pseudo-elements*), que se escriben con dos veces dos puntos (`::`) y apuntan a una parte de un elemento: `::before` y `::after` crean un adorno antes o después del contenido, y `::first-line` es la primera línea de un párrafo. El capítulo 6 usa `::before` para los puntos de la línea de tiempo.

Se pueden escribir varios selectores separados por comas, y la regla se aplica a todos. Así centra Rocío la cabecera, el contenido y el pie con una sola regla:

```
.cabecera,
main,
.pie {
  width: min(100% - 2rem, 60rem);
  margin-inline: auto;
}
```

La función `min()` elige el menor de los dos valores: todo el ancho menos 1 rem por lado, o 60 rem. En una pantalla ancha, gana 60 rem (960 píxeles) y el bloque queda centrado, porque `margin-inline: auto` reparte el sobrante a la izquierda y a la derecha. En un celular, gana el ancho completo menos el margen.

## La cascada: origen, especificidad y orden

Tarde o temprano, dos reglas piden cosas distintas para el mismo elemento. Una dice que el enlace es rojizo y otra que es blanco. El elemento no puede ser de los dos colores, así que el navegador tiene que decidir. El mecanismo con el que decide se llama **cascada** (*cascade*), y le da nombre al lenguaje.

> **Imagínalo así.** Es como un campeonato con desempates. Si dos equipos empatan en puntos, se mira la diferencia de goles; si empatan también ahí, los goles a favor; y si siguen empatados, el resultado entre ellos. Cada criterio solo se usa si el anterior empató. La cascada de CSS funciona igual, con cuatro criterios en orden.

1. **Origen e importancia.** Las reglas vienen de tres lugares: el navegador, que trae sus estilos de fábrica (por eso los enlaces son azules y el `body` tiene 8 píxeles de margen); quien usa el navegador, que puede pedir, por ejemplo, letra más grande; y tú, la **autora** o el **autor** de la página. Tus reglas les ganan a las del navegador. Una declaración con `!important` al final da vuelta ese orden y gana a casi todo; por eso se usa muy poco, solo como último recurso.
2. **En línea o no.** Una declaración en el atributo `style` de la etiqueta le gana a cualquier regla de la hoja de estilos, tenga el selector que tenga.
3. **Especificidad** (*specificity*): qué tan preciso es el selector. Lo explica el apartado siguiente.
4. **Orden.** Si todo lo anterior empató, gana la regla que aparece última. Por eso el orden de los archivos y de las reglas dentro de un archivo importa.

*Diagrama: **La cascada como una serie de desempates.** A la izquierda, cuatro pasos de arriba abajo, unidos por flechas que dicen «si empatan»: ① origen e importancia, ② en línea, ③ especificidad y ④ orden. A la derecha, el caso del botón de Rocío: `.presentacion a` contra `.boton`. Las dos son de la autora y ninguna está en línea, así que se empata en ① y ②. En ③ gana `.presentacion a`, con (0, 1, 1) contra (0, 1, 0), y el paso ④ ni siquiera se mira, aunque `.boton` venga después. Al pie, la aclaración: la especificación tiene un par de pasos más (las capas `@layer` y el ámbito) que este curso no usa.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-3))

### La especificidad, como un marcador

El navegador mide la especificidad de un selector con tres números, que se escriben así: (id, clase, tipo).

- **id**: cuántos selectores de id tiene (`#contacto`).
- **clase**: cuántas clases, atributos y pseudoclases (`.boton`, `[href]`, `:hover`).
- **tipo**: cuántas etiquetas y pseudoelementos (`a`, `li`, `::before`).

El asterisco `*`, que apunta a todo, no cuenta. Algunos ejemplos de la hoja de Rocío: `a` es (0, 0, 1); `.boton` es (0, 1, 0); `.etiquetas li` es (0, 1, 1); `.boton:hover` es (0, 2, 0).

Para comparar dos selectores, se mira **columna por columna, de izquierda a derecha**, como un marcador. Gana el que tiene más en la primera columna donde son distintos, y las demás ya no importan. Las columnas **no se suman**: un selector con un solo id, (1, 0, 0), le gana a uno con once clases, (0, 11, 0). Por eso conviene no dar estilo con ids: una regla con id es muy difícil de vencer, y para cambiarla después terminas escribiendo otra con más ids o con `!important`.

*Diagrama: **La especificidad como un marcador de tres columnas.** Una tabla con seis selectores, del más débil al más fuerte: `a` (0, 0, 1), `main a` (0, 0, 2), `.boton` (0, 1, 0), `.presentacion a` (0, 1, 1), `.etiquetas li:hover` (0, 2, 1) y `#contacto` (1, 0, 0). A la derecha, el recuadro de la regla de oro: no se suman las columnas, un id le gana a once clases. Abajo, qué cuenta en cada columna.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-4))

### Un choque real: el botón que desapareció

La carpeta del capítulo trae una página rota a propósito, `errores/especificidad.html`. Es la presentación de Rocío con una regla más, escrita con buena intención: que los enlaces de la presentación vayan en el color de acento.

```
.presentacion a { color: #b4472f; }   /* (0, 1, 1) */
```

El problema es que el botón «Escríbeme para un encargo» también es un enlace dentro de la presentación. Su regla, `.boton`, le pone letra blanca y fondo rojizo, pero tiene especificidad (0, 1, 0). Las dos empatan en la columna de id; en la de clase, empatan con 1; en la de tipo, `.presentacion a` tiene 1 y `.boton` tiene 0. Gana `.presentacion a`, y el texto del botón queda rojizo sobre fondo rojizo: el botón parece vacío.

Fíjate en algo más. En esa página, la regla nueva está en un `style` del `head`, **antes** del `link` a `estilos.css`. Si decidiera el orden, ganaría `.boton`, que viene después. Pero el orden es el último desempate, y aquí no se llega a usar.

¿Cómo se arregla? Hay varias formas, y todas bajan la especificidad o la igualan. La más limpia es no escribir `.presentacion a`: si los enlaces de la presentación necesitan un color, se les pone una clase propia. Es el patrón de este capítulo: **clases y especificidad baja**, para que gane la regla que esperas y el orden del archivo se pueda leer de arriba abajo.

> **Laboratorio interactivo: Inspector de especificidad: escribe dos selectores y mira cuál gana y por qué**
>
> Dos reglas que le dan color al mismo elemento de la página de Rocío. Escribe cualquier selector en cada una: el laboratorio calcula su especificidad (id, clase, tipo), comprueba si se aplica al elemento elegido y explica, paso a paso, cuál gana. Prueba también `!important`, cambia el orden de las reglas y elige otro elemento. Abajo, la página de Rocío con las dos reglas puestas de verdad: el color que ves lo eligió tu navegador. Empieza con el caso de la página rota: `.presentacion a` contra `.boton`.
>
> En esta copia de la página, el botón lleva además `id="escribeme"`, para que puedas probar un selector de id. Solo estas dos reglas dan color a los textos: si ninguna se aplica, queda el color de fábrica del navegador.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-lab-1

### Práctica (en el navegador): Panel Estilos: la regla tachada y la regla que le ganó

Vas a abrir la página rota del capítulo y a encontrar, en el panel Estilos (*Styles*), qué regla perdió y por qué. Necesitas la carpeta `cap04_css_cascada_y_caja/` del proyecto y Chrome o Edge.

1. Abre `cap04_css_cascada_y_caja/errores/especificidad.html` con doble clic. El botón de la presentación parece un rectángulo vacío.
2. Haz clic derecho sobre el botón y elige «Inspeccionar». Se abren las DevTools con el enlace `<a class="boton">` elegido en el panel Elementos.
3. En la pestaña Estilos, busca la propiedad `color`. Aparece en varias reglas. Anota de qué archivo y línea viene cada una (se ve a la derecha de cada regla) y cuál está tachada.
4. Pasa el ratón sobre el selector `.presentacion a` y luego sobre `.boton`. Chrome muestra un recuadro con la especificidad de cada uno.
5. Desmarca la casilla que aparece al pasar el ratón junto a `color: #b4472f` en la regla `.presentacion a`. Mira el botón. Vuelve a marcarla.

**Qué observar:** arriba está `.presentacion a`, que viene de `especificidad.html` (el `style` de la línea 16), con `color: #b4472f` sin tachar. Más abajo, `.boton`, de `estilos.css` (línea 68), con `color: #ffffff` tachado, y más abajo todavía `a`, de `estilos.css` (línea 21), también tachado. La última, rotulada *user agent stylesheet*, es la regla de fábrica del navegador, que también pierde. La especificidad es (0, 1, 1) para la primera y (0, 1, 0) para `.boton`: gana la más específica, aunque `estilos.css` se cargue después. Al desmarcar la declaración, gana `.boton` y el texto aparece en blanco. Ese cambio vive solo en tu navegador: al recargar, vuelve el error.

## Herencia

Algunas propiedades pasan de padres a hijos sin que nadie lo pida. En la hoja de Rocío, el color del texto se escribe una sola vez, en el `body`:

```
body {
  margin: 0;
  color: #2b2522;
  background: #fffaf5;
}
```

Y sin embargo, los títulos, los párrafos, las fechas y el pie salen en ese color. Es la **herencia** (*inheritance*): si un elemento no tiene ninguna regla para una propiedad heredable, toma el valor de su padre, que a su vez lo tomó del suyo, hasta llegar a alguien que la tenga.

> **Imagínalo así.** Es como el apellido. Nadie tiene que anotar el apellido de cada hijo en una lista aparte: se hereda de los padres. Pero no todo se hereda: el corte de pelo de la madre no pasa a los hijos. En CSS es igual: se heredan algunas propiedades, no todas.

La regla práctica: **se heredan las propiedades del texto y no las de la caja**. Se heredan `color`, `font-family`, `font-size`, `line-height`, `text-align` y `list-style`, entre otras. No se heredan `margin`, `padding`, `border`, `background`, `width` ni `display`. Tiene sentido: si el borde se heredara, cada párrafo dentro de una tarjeta con borde tendría su propio borde.

Dos detalles. Primero, una regla directa siempre le gana a la herencia, por baja que sea su especificidad: los enlaces no salen en el color del `body` porque el navegador tiene su propia regla para `a` (los pinta de azul) y la hoja de Rocío los pone rojizos. Segundo, hay cuatro palabras que sirven como valor de cualquier propiedad para forzar el comportamiento: `inherit` (toma el valor del padre), `initial` (el valor de fábrica de la propiedad), `unset` (hereda si la propiedad es de las que se heredan; si no, usa el de fábrica) y `revert` (vuelve a lo que diría el navegador). El botón de Rocío usa una parecida: `font: inherit` hace que el botón use la misma letra que el texto que lo rodea.

*Diagrama: **La herencia en el árbol de la página.** A la izquierda, una rama del árbol de la página de Rocío: `body`, con su `color`, y debajo `main`, `section`, `article` y el párrafo `p.fechas`. El color baja por toda la rama, con una marca en cada nivel; un borde de ejemplo en el `body` no baja a ningún hijo. A la derecha, dos listas: se heredan las propiedades del texto (`color`, `font-family`, `font-size`, `line-height`, `text-align`, `list-style`); no se heredan las de la caja (`margin`, `padding`, `border`, `background`, `width`, `display`). Al pie, las cuatro palabras para forzar: `inherit`, `initial`, `unset` y `revert`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-5))

### Práctica (en el navegador): Pestaña Calculado: el valor final de una propiedad heredada y de dónde viene

Vas a buscar, en la pestaña Calculado (*Computed*), el color final de un texto que no tiene ninguna regla de color propia, y a seguirlo hasta la regla de donde viene.

1. Abre `cap04_css_cascada_y_caja/index.html` con doble clic y abre las DevTools con F12.
2. En el panel Elementos, elige el párrafo de fechas del primer trabajo: `<p class="fechas">`, el que dice «marzo de 2022 a hoy». Una forma rápida es hacer clic derecho sobre ese texto en la página y elegir «Inspeccionar».
3. En la pestaña Estilos, baja hasta encontrar el bloque «Heredado de body» (*Inherited from body*). Mira qué propiedades tiene y cuáles se ven en gris.
4. Cambia a la pestaña Calculado. Marca la casilla Mostrar todo (*Show all*) y escribe `color` en el filtro. Despliega la propiedad con la flecha.
5. Repite con el párrafo del pie (`<footer class="pie">`, el texto «© 2026 Rocío Andrade…») y la propiedad `font-size`.

**Qué observar:** el párrafo de fechas no tiene ninguna regla de color, y aun así su color calculado es `rgb(43, 37, 34)`, que es `#2b2522` escrito de otra forma. Al desplegarlo, Calculado dice que viene de la regla `body` de `estilos.css`. En Estilos, dentro de «Heredado de body», `color` se ve normal, pero `margin` y `background` aparecen en gris: están en esa regla, pero no se heredan. En el pie, el párrafo tiene un `font-size` calculado de `14.4px`: lo hereda de `.pie`, que pide `0.9rem` (0,9 × 16 = 14,4 píxeles).

## El modelo de caja: contenido, relleno, borde y margen, y `box-sizing`

Para el navegador, **cada elemento es una caja** rectangular. Un párrafo es una caja, un título es una caja, un enlace es una caja, aunque no se vea su contorno. Y cada caja tiene cuatro capas, de adentro hacia afuera. Es el **modelo de caja** (*box model*).

> **Imagínalo así.** Piensa en un cuadro colgado en la pared. Está la lámina, que es lo que importa. Alrededor, el paspartú, el cartón blanco que le da aire. Después, el marco. Y entre ese cuadro y el de al lado, un espacio de pared vacía. Cada elemento de una página tiene esas mismas cuatro capas.

1. **El contenido** (*content*): el texto o la imagen. Es la lámina.
2. **El relleno** (*padding*): espacio entre el contenido y el borde, del mismo fondo que la caja. Es el paspartú.
3. **El borde** (*border*): la línea alrededor, que puede tener grosor, estilo y color, o no existir. Es el marco.
4. **El margen** (*margin*): espacio transparente por fuera del borde, que separa la caja de sus vecinas. Es la pared entre cuadros.

Las cuatro se pueden fijar por lado: `padding-top`, `padding-right`, `padding-bottom` y `padding-left`, y lo mismo con `margin` y `border`. O todas a la vez, con una propiedad abreviada: `padding: 1rem` es 1 rem por los cuatro lados; `padding: 0.75rem 1.25rem` es arriba y abajo, y luego a los lados. Las habilidades de Rocío son cajas pequeñas con las cuatro capas:

```
.etiquetas li {
  display: inline-block;
  margin: 0 0.5rem 0.5rem 0;    /* arriba, derecha, abajo, izquierda */
  padding: 0.25rem 0.75rem;
  border: 1px solid #eadfd6;
  background: #ffffff;
}
```

### ¿Cuánto mide una caja?

Aquí está la trampa más famosa del CSS. Si escribes `width: 256px` en una caja con 16 píxeles de relleno y 1 de borde, ¿cuánto mide de ancho? Depende de la propiedad **`box-sizing`**.

- Con **`content-box`**, el valor por omisión, `width` es solo el contenido. El relleno y el borde se suman por fuera: 256 + 16 + 16 + 1 + 1 = **290 píxeles**. La caja ocupa más de lo que escribiste.
- Con **`border-box`**, `width` incluye el relleno y el borde. La caja mide **256 píxeles**, y al contenido le quedan 256 − 32 − 2 = 222.

En ninguno de los dos casos el margen entra en la cuenta: siempre va por fuera.

*Diagrama: **El modelo de caja de una tarjeta.** A la izquierda, cuatro rectángulos uno dentro de otro: el contenido en el centro; el relleno de 16 píxeles; el borde de 1 píxel; y por fuera, rayado, el margen de 24 píxeles. A la derecha, la cuenta del ancho con `width: 256px`. Con `content-box`, la caja visible mide 290 píxeles, con dos barras que muestran la diferencia. Con `border-box`, mide 256 y el contenido se queda con 222. Al pie: el margen nunca entra en `width`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-6))

Con `content-box`, cada vez que agregas relleno o borde tienes que restar a mano. Dos columnas de 50 % con un poco de relleno ya no caben una al lado de la otra. Por eso casi todas las páginas modernas empiezan con la misma regla, y la de Rocío también:

```
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

El selector `*` apunta a todos los elementos, y `*::before` y `*::after`, a sus adornos. Con esta regla, el ancho que escribes es el ancho que ocupa la caja.

### Márgenes que se juntan

Un detalle que sorprende al principio: cuando dos bloques quedan uno encima del otro, **sus márgenes verticales no se suman, se juntan** (*margin collapsing*). Si un párrafo tiene 16 píxeles de margen abajo y el siguiente tiene 16 arriba, entre los dos hay 16, no 32. Gana el mayor. Pasa solo con los márgenes de arriba y abajo de los bloques, nunca con los de los lados. Si alguna vez un espacio vertical te parece más chico de lo que pediste, probablemente sea esto.

> **Laboratorio interactivo: La caja por dentro: mueve el relleno, el borde y el margen y mira el tamaño final**
>
> Una tarjeta de proyecto de Rocío dibujada con CSS de verdad: el contenido, el relleno, el borde y el margen, cada uno de su color. Mueve el ancho, el relleno, el borde y el margen, y cambia entre `content-box` y `border-box`. Abajo, tres cifras que mide tu navegador sobre la caja dibujada: el ancho del contenido, el de borde a borde y el lugar que ocupa con el margen. Empieza con los valores de la figura (256, 16, 1 y 24) y compara las dos formas de medir.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-lab-2

### Práctica (en el navegador): El diagrama de caja de las DevTools: cambia el relleno y el margen con el ratón

Vas a mirar las cuatro capas de una tarjeta real de la página de Rocío y a cambiarlas en vivo, sin tocar el archivo.

1. Abre `cap04_css_cascada_y_caja/proyectos.html` con doble clic y abre las DevTools con F12.
2. En el panel Elementos, elige el `<div class="tarjeta-texto">` de la primera tarjeta («Cuentos del río»). Al pasar el ratón sobre él, la página pinta el contenido en celeste, el relleno en verde y el margen en naranja.
3. Ve a la pestaña Calculado. Arriba está el diagrama de caja, con cuatro rectángulos: *margin*, *border*, *padding* y, en el centro, el ancho por el alto del contenido. Anota los números.
4. Haz doble clic en el número del relleno de la izquierda, escribe `32` y pulsa Enter. Mira cómo cambian el diagrama y la tarjeta.
5. Elige ahora el `<li class="tarjeta">` que la contiene. Mira su borde y su margen de abajo.

**Qué observar:** el `div` tiene 16 píxeles de relleno por los cuatro lados (`1rem`), sin borde ni margen. Al subir el relleno izquierdo a 32, el ancho del contenido baja exactamente 16 píxeles y el texto se corre, pero la tarjeta no crece: el `div` ocupa el ancho disponible y el relleno se lo quita al contenido. El `li` tiene 1 píxel de borde por lado y 24 píxeles de margen abajo (`1.5rem`), el espacio entre una tarjeta y la siguiente. El ancho exacto del contenido depende del tamaño de tu ventana. Como en la otra práctica, los cambios desaparecen al recargar.

## `display`: bloque, en línea y lo que viene después

Todas las cajas tienen las cuatro capas, pero no todas se acomodan igual en la página. Lo decide la propiedad **`display`**. Cada etiqueta trae un valor de fábrica, y CSS lo puede cambiar sin cambiar lo que la etiqueta significa.

- **`block`** (de **bloque**): la caja empieza en una línea nueva y ocupa todo el ancho disponible, como un párrafo. Acepta `width`, `height` y márgenes por los cuatro lados. Son de bloque `p`, `h1` a `h6`, `ul`, `section`, `header`, `div` y casi todas las etiquetas de estructura.
- **`inline`** (**en línea**): la caja va dentro de la línea de texto, como una palabra, y ocupa solo lo que mide su contenido. Ignora `width` y `height`, y sus márgenes de arriba y abajo no empujan a nadie. Son en línea `a`, `em`, `strong`, `span` y `time`.
- **`inline-block`** (**en línea y de bloque**): va dentro de la línea, como una palabra, pero acepta ancho, relleno y márgenes como un bloque. Es como Rocío pone, en este capítulo, su menú y sus habilidades uno al lado del otro: cada elemento es una caja `inline-block` que se acomoda como una palabra en un renglón y pasa al siguiente si no cabe.
- **`none`**: la caja desaparece y no ocupa lugar. Sirve, por ejemplo, para que el menú no salga al imprimir la página.

*Diagrama: **Los valores de `display`.** Tres columnas. En `block`, tres cajas (`h2`, `p` y `ul`) una debajo de la otra, cada una de todo el ancho. En `inline`, un párrafo con un `em` y un enlace que van dentro del renglón. En `inline-block`, el menú y las habilidades de Rocío como cajas con relleno y borde, una al lado de la otra, que bajan al renglón siguiente cuando no caben. Abajo, `none` en línea punteada (desaparece) y, en otro color, `flex` y `grid`, lo que viene en el capítulo 6. Al pie, el `display` de fábrica de las etiquetas más comunes.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html#04-diagrama-7))

Hay un detalle del menú que muestra por qué el modelo de caja y `display` van juntos. Un enlace es `inline`: si le pones relleno arriba y abajo, se pinta, pero no empuja las líneas de alrededor, y el área donde se puede hacer clic queda rara. Con `display: inline-block`, el relleno cuenta de verdad, y el enlace se vuelve una caja cómoda para tocar con el dedo:

```
.menu li { display: inline-block; }

.menu a {
  display: inline-block;
  padding: 0.5rem 0.75rem;
  text-decoration: none;
}
```

`inline-block` resuelve lo de hoy, pero tiene límites: no reparte el espacio sobrante, no alinea bien cajas de distinta altura y deja un pequeño espacio entre elementos (el del salto de línea en el HTML). Para eso existen dos valores más de `display`: **`flex`** y **`grid`**, que convierten a la caja en un contenedor que acomoda a sus hijos en una fila, en una columna o en una cuadrícula. Son el tema del capítulo 6, [Maquetación con Flexbox y Grid](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html). La especificación moderna, además, describe `display` con dos palabras (cómo se acomoda la caja por fuera y cómo acomoda a sus hijos por dentro: `display: block flow`), pero las formas cortas de este capítulo siguen siendo las de todos los días.

> **En la práctica.** Las hojas de estilo de los sitios grandes suelen tener miles de reglas, y la especificidad es lo que más se descontrola. Por eso hay convenciones para nombrar clases, como BEM (bloque, elemento y modificador: `tarjeta`, `tarjeta__titulo`, `tarjeta--destacada`), cuyo objetivo es que casi todos los selectores tengan una sola clase, (0, 1, 0), y que gane siempre el orden del archivo. Los marcos de CSS, como Bootstrap, y las bibliotecas de clases utilitarias, como Tailwind CSS, siguen la misma idea. El CSS moderno agregó dos herramientas para lo mismo: la pseudoclase `:where()`, que tiene especificidad cero, y las capas de cascada (`@layer`), que deciden antes que la especificidad. La página de Rocío no necesita nada de eso: con clases simples y un archivo ordenado, la cascada trabaja sola. Cómo se organizan los estilos de una aplicación grande, con tokens de diseño y esas bibliotecas, está en [«Frontend»](https://aaramirez.github.io/frontend/08-estilos.html).

## Lo que te llevas

**Estilos con clases y especificidad baja, para que la cascada trabaje a tu favor.** Una regla de CSS tiene un selector, que dice a quién se aplica, y declaraciones de propiedad y valor, que dicen qué cambia y cómo. El CSS va en un archivo aparte, enlazado con `link` desde todas las páginas. Los selectores apuntan por etiqueta, clase, id, atributo, posición o estado. Cuando dos reglas chocan, la cascada desempata en orden: origen e importancia, estilo en línea, especificidad (id, clase, tipo, comparada columna por columna) y, al final, el orden. Las propiedades del texto se heredan de padres a hijos; las de la caja, no. Cada elemento es una caja de contenido, relleno, borde y margen, y con `box-sizing: border-box` el ancho que escribes es el que ocupa. `display` decide si la caja es un bloque, va en línea o las dos cosas. Y las DevTools te muestran todo en vivo: la regla tachada, el valor calculado y el diagrama de la caja. En el capítulo siguiente, la página de Rocío recibe su tipografía, sus colores como variables, un tema oscuro e imágenes que pesan poco.

## Pruébate

### Pruébate

- **En la regla `.boton { color: #ffffff; }`, ¿cuál es el selector, cuál la propiedad y cuál el valor?**
  Respuesta: El selector es `.boton` (todo elemento con esa clase), la propiedad es `color` y el valor es `#ffffff`.
- **¿Por qué la página de Rocío pone sus estilos en `css/estilos.css` y no en un `style` dentro de cada página?**
  Respuesta: Porque un archivo aparte lo comparten las tres páginas: un cambio llega a todas, el HTML queda limpio y el navegador lo descarga una vez y lo guarda en caché.
- **¿Cuál es la especificidad de `.etiquetas li:hover` y le gana a `#contacto a`?**
  Respuesta: `.etiquetas li:hover` es (0, 2, 1): dos en la columna de clase (la clase y la pseudoclase) y uno en la de tipo. `#contacto a` es (1, 0, 1). Gana `#contacto a`, porque se decide en la primera columna, la de id.
- **Dos reglas tienen la misma especificidad y le dan colores distintos al mismo enlace. ¿Cuál gana?**
  Respuesta: La que aparece última, porque el orden es el último desempate de la cascada.
- **El `body` de Rocío tiene `color: #2b2522` y un fondo crema. ¿Por qué los párrafos heredan el color y no repiten el fondo como si fuera suyo?**
  Respuesta: Porque `color` es una propiedad del texto y se hereda; `background` es de la caja y no se hereda. Los párrafos no tienen fondo propio: lo que se ve detrás es el fondo del `body`.
- **Una caja tiene `width: 300px`, `padding: 20px` y `border: 2px solid`. ¿Cuánto mide de ancho con `content-box` y con `border-box`?**
  Respuesta: Con `content-box`, 300 + 40 + 4 = 344 píxeles. Con `border-box`, 300 píxeles, y al contenido le quedan 256.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre los píxeles de CSS y los píxeles físicos de una pantalla de celular?
   Pista: busca «CSS pixel device pixel ratio».
2. ¿Qué hacen los «reset» y los «normalize» de CSS, y por qué los navegadores traen estilos distintos de fábrica?
   Pista: busca «CSS reset normalize.css».
3. ¿Qué es el contexto de formato de bloque y qué tiene que ver `display: flow-root` con los márgenes que se juntan?
   Pista: busca «block formatting context flow-root».
4. ¿Por qué se llama «hexadecimal» la notación de colores, y cuántos colores distintos se pueden escribir con seis cifras?
   Pista: busca «sistema hexadecimal colores web».
5. ¿Qué son los preprocesadores de CSS como Sass, y qué cosas que antes solo ellos hacían ya llegaron al CSS de los navegadores?
   Pista: busca «Sass vs CSS nesting variables».

## Para saber más

### Para saber más

- [The cascade](https://web.dev/learn/css/the-cascade) · el capítulo de web.dev sobre la cascada, con origen, importancia y orden, en inglés
- [Specificity](https://web.dev/learn/css/specificity) · web.dev sobre la especificidad, con ejemplos para practicar, en inglés
- [Especificidad](https://developer.mozilla.org/es/docs/Web/CSS/Specificity) · la referencia de MDN, con :is(), :not() y :where()
- [Box model](https://web.dev/learn/css/box-model) · web.dev sobre el modelo de caja y box-sizing, en inglés
- [CSS features reference](https://developer.chrome.com/docs/devtools/css/reference) · las pestañas Estilos y Calculado de las DevTools de Chrome: la especificidad al pasar el ratón, lo heredado y el diagrama de caja, en inglés
- [Cascading Style Sheets, designing for the Web: la historia de CSS](https://www.w3.org/Style/LieBos2e/history/) · el capítulo de Håkon Wium Lie y Bert Bos sobre cómo nació CSS, en inglés

---

# Texto, color e imágenes

*Tu página ya tiene cajas bien medidas, pero todavía se ve como un documento: letra por defecto, colores sueltos repetidos en diez reglas e imágenes que pesan más de lo necesario. Este capítulo le da voz propia: una tipografía que se lee bien, una paleta guardada en variables que cambia de tema claro a oscuro con un bloque, bordes redondeados y sombras, y unas imágenes que pesan la mitad sin verse peor. Las cifras de peso se midieron con las imágenes de la página de Rocío.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html.

## Tipografía: familias, tamaño, interlineado y fuentes web

Abre la carpeta `cap04_css_cascada_y_caja/` del proyecto y mira la página de Rocío. Las cajas ya están en su sitio, pero el texto sale en la letra que el navegador trae por defecto, todo del mismo tamaño y con las líneas pegadas. Se lee, pero cuesta. En este capítulo trabajas sobre `cap05_texto_color_e_imagenes/`, que es la misma página con todo lo que vas a ver aquí. Compara las dos carpetas cuando quieras: el cambio está casi todo en `css/estilos.css`.

> **Imagínalo así.** Piensa en un libro bien impreso. Nadie se fija en la letra, en el espacio entre renglones ni en el ancho de la columna: simplemente se lee sin esfuerzo. Pero si alguien imprime el mismo texto con renglones apretados y de lado a lado de una hoja horizontal, el lector se cansa en dos páginas. La **tipografía** (*typography*) es eso: las decisiones sobre la letra que nadie nota cuando están bien.

CSS controla la letra con cuatro decisiones. La primera es la **familia tipográfica** (*font family*), el diseño de las letras. Se elige con `font-family`, y se escribe una lista, no un solo nombre: el navegador usa la primera que tenga instalada y, si no tiene ninguna, la **familia genérica** del final. Hay tres genéricas que importan: `serif`, con remates en las puntas de las letras, como Georgia; `sans-serif`, sin remates, como la letra de tu sistema operativo; y `monospace`, donde todas las letras miden lo mismo, la del código. Rocío usa dos familias, guardadas en variables que verás más adelante:

```
--fuente-texto: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
--fuente-titulos: Georgia, "Times New Roman", serif;
```

La primera lista se llama **pila de fuentes del sistema** (*system font stack*): `system-ui` pide la letra del sistema operativo de quien visita, y los nombres que siguen son las de Apple, Windows y Android por si el navegador no entiende `system-ui`. Cada persona ve la página con la letra que ya conoce, y no se descarga nada. Los nombres con espacios van entre comillas.

La segunda decisión es el **tamaño** (*font size*). Rocío pone el texto en `1.0625rem` y los títulos más grandes: `2.75rem` el `h1` y `1.75rem` los `h2`. La unidad `rem` vale el tamaño de letra que eligió la persona en su navegador, que casi siempre es 16 píxeles; así, quien agrandó la letra en su configuración la ve agrandada también en tu página. El capítulo 7 compara todas las unidades.

La tercera es el **interlineado** (*line height*), la altura de cada renglón. Con `line-height: 1.6`, cada línea mide 1,6 veces el tamaño de la letra, y lo que sobra es aire, repartido arriba y abajo. Se escribe sin unidad a propósito: así cada elemento lo calcula con su propio tamaño, y los títulos, que son grandes, usan `1.2` para no quedar separados de más. La cuarta es la **medida** (*measure*), cuántos caracteres caben en cada línea. Con `p { max-width: 65ch; }`, ningún párrafo pasa de unos 65 caracteres: la unidad `ch` es el ancho de un número cero en la letra actual. Las líneas larguísimas cansan porque el ojo se pierde al volver al principio del renglón siguiente.

*Diagrama: **Las medidas del texto.** A la izquierda, la palabra «Rocío» con sus líneas guía: la línea base, sobre la que se apoyan las letras; la altura de la x; las mayúsculas y los trazos que bajan. La llave interior es `font-size`; la de afuera, más alta, es `line-height`: la diferencia es el aire entre renglones. A la derecha, dos párrafos: uno sin límite de ancho y otro con `max-width: 65ch`. Abajo, las tres familias que usa la página: serif para los títulos, sans serif para el texto y monoespaciada para el código.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-1))

### Fuentes web

¿Y si quieres una letra que la persona no tiene instalada? Para eso están las **fuentes web** (*web fonts*): archivos de fuente que tu sitio publica junto con el HTML y que el navegador descarga. Se declaran con la regla `@font-face`, que le pone nombre a un archivo, y después se usan en `font-family` como cualquier otra:

```
@font-face {
  font-family: "Mi Letra";
  src: url("../fuentes/mi-letra.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}

body { font-family: "Mi Letra", system-ui, sans-serif; }
```

El formato recomendado es **WOFF2** (*Web Open Font Format 2*, formato abierto de fuentes para la web), que viene comprimido; la documentación de MDN dice que, para publicar en la web, en general es lo mejor. La línea `font-display: swap` decide qué pasa mientras el archivo llega: el texto aparece de inmediato con la letra de reserva y se cambia por la tuya cuando termina de bajar, en lugar de quedar invisible. `@font-face` funciona en todos los navegadores desde hace más de una década.

Hay servicios públicos con miles de fuentes libres, como Google Fonts, que te dan el archivo o el enlace listo. Antes de usar uno, ten en cuenta dos cosas. Cada fuente es un archivo más que baja antes de que el texto se vea como quieres, y cada grosor (normal, negrita, cursiva) suele ser otro archivo. Y la licencia: una fuente es software, y no todas se pueden publicar. **La página de Rocío no usa fuentes web**, a propósito: con Georgia y la letra del sistema se ve bien en todas partes, no depende de ningún servidor ajeno y no agrega ni un byte. Si pones una en tu página, que sea una o dos, en WOFF2 y con `font-display: swap`.

## Color: nombres, hexadecimal, `rgb`, `hsl` y `oklch`

Una pantalla arma cada color mezclando tres luces: roja, verde y azul. CSS te deja escribir esa mezcla de varias formas, y todas llegan al mismo píxel. Tomemos el color de acento de Rocío, el terracota de sus enlaces y su botón:

```
a { color: #b4472f; }               /* hexadecimal */
a { color: rgb(180 71 47); }        /* rojo, verde y azul de 0 a 255 */
a { color: hsl(11 59% 45%); }       /* matiz, saturación, luminosidad */
a { color: oklch(54.1% 0.147 34); } /* luminosidad percibida, croma, matiz */
```

Los **nombres** (*named colors*) como `tomato` o `steelblue` son cómodos para probar, pero son unos 150 fijos, y casi nunca coinciden con el tono que quieres. El **hexadecimal** (*hex color*) es el más común: `#b4472f` son tres pares de cifras en base 16, de `00` a `ff`, uno por luz. Es la forma en que te lo da casi cualquier programa de diseño. **`rgb()`** dice lo mismo en base 10, de 0 a 255, y acepta un cuarto valor para la transparencia: `rgb(0 0 0 / 0.15)` es negro al 15 %, el de la sombra del retrato.

**`hsl()`** (*hue, saturation, lightness*, matiz, saturación y luminosidad) piensa como una persona: el matiz es un ángulo en la rueda de colores (0 es rojo, 120 verde, 240 azul), la saturación va del gris al color puro y la luminosidad del negro al blanco. Sirve para hacer variantes: el mismo matiz, más claro o más oscuro. Pero tiene una trampa. El amarillo puro y el azul puro tienen los dos «50 % de luminosidad» en `hsl`, y el ojo ve el amarillo casi blanco y el azul oscuro.

**`oklch()`** corrige esa trampa. Su primer número es la luminosidad **como la percibe el ojo**: el amarillo puro da 96,8 % y el azul puro 45,2 %. El segundo es el **croma** (*chroma*), cuánto color hay, y el tercero el matiz. Como la luminosidad es pareja, subirla 10 puntos aclara lo mismo a un rojo que a un azul, y eso hace mucho más fácil armar una paleta o un tema oscuro que se vea parejo. Las cifras de este capítulo se calcularon con las fórmulas públicas de OKLab, el espacio de color de Björn Ottosson (2020) del que sale `oklch`. Según MDN, `oklch()` funciona en todos los navegadores principales desde mayo de 2023.

*Diagrama: **Un color, cinco escrituras.** Arriba, la muestra del acento de Rocío y sus cinco formas: el nombre (no hay uno para este tono), `#b4472f`, `rgb(180 71 47)`, `hsl(11 59% 45%)` y `oklch(54.1% 0.147 34)`. Abajo, por qué existe `oklch`: el amarillo y el azul puros dicen «50 %» en `hsl`, pero el ojo los ve muy distintos; `oklch` los mide como los vemos, 96,8 % contra 45,2 %.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-2))

¿Cuál usar? En tu página, la que te resulte cómoda. El hexadecimal es el más común y basta para empezar. `oklch` vale la pena cuando armes una paleta propia o el tema oscuro. Lo que sí importa, más que la notación, es el **contraste** (*contrast*): la diferencia de luminosidad entre el texto y su fondo. Las pautas de accesibilidad WCAG piden al menos **4,5 a 1** para el texto normal y 3 a 1 para el texto grande. El capítulo 8 lo explica a fondo; aquí basta con medirlo.

La página de Rocío tiene un problema puesto a propósito. Su gris para textos secundarios, `--color-suave: #9a8d85`, el del oficio, las fechas y el pie, tiene un contraste de **3,1 a 1** sobre el fondo `#fffaf5`. Se ve elegante y no alcanza el mínimo: quien ve poco o lee el teléfono al sol no lo distingue bien. Lo dejamos así hasta el capítulo 8, que lo cambia por `#6b5f58` (5,95 a 1). Las herramientas del navegador te lo muestran sin hacer cuentas.

### Práctica (en el navegador): El contraste del texto suave, con el selector de color

Vas a medir el contraste del oficio de Rocío con el selector de color de las herramientas del desarrollador de Chrome o Edge. Necesitas la carpeta `cap05_texto_color_e_imagenes/` del proyecto (lo descargaste en el capítulo 2).

1. Abre `index.html` de esa carpeta con doble clic.
2. Haz clic derecho sobre «Ilustradora y diseñadora gráfica en Medellín» y elige **Inspeccionar**. Se abre el panel **Elementos** (*Elements*) con el párrafo `.oficio` seleccionado.
3. En el panel **Estilos** (*Styles*), busca la regla `.oficio` y su línea `color: var(--color-suave)`. Haz clic en el cuadradito de color que aparece al lado.
4. En el selector, abre la sección **Relación de contraste** (*Contrast ratio*). Mira el número y las marcas de AA y AAA.
5. Arrastra el punto del selector hacia lo más oscuro hasta que aparezca la marca de AA. Anota el color que quedó.
6. Recarga la página.

**Qué observar:** el contraste es de 3,1 y no tiene la marca de AA, que pide 4,5 para un texto de este tamaño. Al oscurecer el gris, el número sube y aparece la marca: el color que encontraste cumple, y se parece al `#6b5f58` que pondrá el capítulo 8. Al recargar, el cambio desaparece: solo existía en tu navegador. Si tu sistema está en modo oscuro, verás el gris claro del tema oscuro, que sí cumple; repite la práctica después de la de Renderizado, más abajo, con el tema claro forzado.

## Variables de CSS (propiedades personalizadas) y un tema claro y oscuro

En la carpeta del capítulo 4, el terracota `#b4472f` aparece escrito a mano en dos reglas, la de los enlaces y la del botón, y una versión más oscura, `#8f3824`, en el botón cuando pasas el ratón. Si Rocío decide un día que su acento es verde, tiene que encontrar cada aparición y no olvidar ninguna.

> **Imagínalo así.** En una receta de cocina que se usa en un restaurante, no dice «agrega 7 gramos de la sal de la marca X». Dice «agrega una cucharadita de sal de la casa», y en la primera página del recetario está escrito qué sal es la de la casa. Si mañana cambian de proveedor, se corrige esa página y todas las recetas siguen sirviendo.

Las **variables de CSS**, cuyo nombre oficial es **propiedades personalizadas** (*custom properties*), son esa primera página. Se declaran con dos guiones al principio del nombre y se leen con `var()`:

```
:root {
  --color-fondo: #fffaf5;
  --color-texto: #2b2522;
  --color-acento: #b4472f;
  --radio: 0.75rem;
}

body   { background: var(--color-fondo); color: var(--color-texto); }
a      { color: var(--color-acento); }
.boton { background: var(--color-acento); border-radius: var(--radio); }
```

`:root` es el elemento raíz del documento, la etiqueta `<html>`. Lo que se declara ahí lo heredan todos los elementos, como cualquier propiedad heredable que viste en el capítulo 4. Desde ahora, ninguna regla de la página de Rocío tiene un color escrito a mano: todas lo piden por su nombre. Cambiar el acento es cambiar una línea. Rocío guarda en variables los colores, las dos familias tipográficas, el espacio base, el radio de las esquinas y el ancho máximo del contenido. Las variables de CSS funcionan en todos los navegadores desde abril de 2017.

El nombre de cada variable dice **para qué** se usa, no cómo se ve: `--color-acento`, no `--terracota`. Así el nombre sigue siendo cierto aunque el valor cambie, y eso es justo lo que permite el siguiente paso.

### El tema oscuro

Muchas personas usan su teléfono o su computador en **modo oscuro** (*dark mode*): fondos negros y letras claras, más cómodos de noche. El sistema operativo le cuenta esa preferencia al navegador, y CSS la puede leer con la **consulta de medios** (*media query*) `prefers-color-scheme`. Como cada regla de Rocío lee variables, el tema oscuro no tiene que tocar ninguna regla: solo redefine las variables.

```
@media (prefers-color-scheme: dark) {
  :root {
    --color-fondo: #1d1a18;
    --color-texto: #f3ebe4;
    --color-suave: #c3b5aa;
    --color-acento: #f08a6c;
    --color-acento-texto: #1d1a18;
  }
}
```

Cuando la condición se cumple, este bloque gana por orden en la cascada, porque está después, y cada `var(--color-fondo)` de la página pasa a valer el color oscuro. Fíjate en el acento: en oscuro no sirve el mismo terracota, porque sobre un fondo casi negro no llega al contraste; se usa uno más claro, `#f08a6c`, y la letra del botón pasa a ser oscura. Un tema oscuro es otro juego de valores pensado para ese fondo, no una inversión de colores. La consulta `prefers-color-scheme` funciona en todos los navegadores desde enero de 2020.

Falta un detalle, en la primera línea de `:root`: `color-scheme: light dark;`. Le avisa al navegador que tu página sabe verse en los dos temas, y así pinta también sus propias piezas, como las barras de desplazamiento y los campos de formulario, en el tema que corresponde.

*Diagrama: **Las variables y los dos temas.** A la izquierda, el bloque `:root` con tres variables y su valor claro y, debajo, el bloque `@media (prefers-color-scheme: dark)` con los mismos nombres y otros valores. En el centro, tres reglas que no tienen colores propios: piden `var(--color-fondo)` o `var(--color-acento)`. A la derecha, la cabecera de Rocío en claro y en oscuro. Abajo, quién elige: la preferencia del sistema operativo llega al navegador, y el navegador aplica el segundo juego de valores.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-3))

> **Laboratorio interactivo: Paleta en vivo: cambia una variable y mira toda la página cambiar**
>
> La página de Rocío está dibujada con sus variables. Cambia el acento, el fondo, el texto, el texto suave o los bordes con los selectores de color, en tema claro o en tema oscuro, y mira qué partes de la página cambian, el CSS que resulta y si cada par de colores llega al contraste mínimo. El botón de tema simula lo que pide `prefers-color-scheme`. Prueba a oscurecer el texto suave hasta que diga «cumple».
>
> La página de la derecha es la de Rocío, con el CSS de `cap05_texto_color_e_imagenes/` resumido. Cada color sale de una variable de `:root`. El botón de tema simula lo que hace `prefers-color-scheme`: aplica el bloque oscuro como si tu sistema lo pidiera.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-lab-1

### Práctica (en el navegador): El tema oscuro sin cambiar tu sistema, desde Renderizado

Vas a ver la página de Rocío en tema oscuro sin tocar la configuración de tu computador, con la pestaña **Renderizado** (*Rendering*) de las herramientas de Chrome o Edge. Usa la carpeta `cap05_texto_color_e_imagenes/`.

1. Abre `index.html` y las herramientas del desarrollador con F12 (en Mac, Cmd+Opción+I).
2. Abre el menú de comandos con Ctrl+Mayús+P (en Mac, Cmd+Mayús+P), escribe «Renderizado» (o *Rendering*) y elige **Mostrar Renderizado**. Aparece una pestaña abajo.
3. Busca la opción **Emular la función multimedia de CSS prefers-color-scheme** (*Emulate CSS media feature prefers-color-scheme*) y elige `prefers-color-scheme: dark`.
4. Ve a **Elementos**, selecciona la etiqueta `<html>` y, en **Estilos**, busca las dos reglas `:root`. Mira cuál está tachada.
5. Vuelve a Renderizado y elige `prefers-color-scheme: light`.

**Qué observar:** con `dark`, la página entera pasa a fondo oscuro y letras claras, y el retrato, el botón y los enlaces cambian de tono, sin recargar. En **Estilos** ves los dos `:root`: las variables del primero aparecen tachadas porque el del bloque oscuro les gana. El HTML no cambió, ni las demás reglas. En Firefox se emula desde el menú de las herramientas (el botón con el sol y la luna en el inspector), y en Safari desde el menú Desarrollo.

## Fondos, bordes redondeados y sombras

Tres propiedades le dan a la página su terminación: el fondo, las esquinas y las sombras.

El **fondo** (*background*) más simple es un color: `background: var(--color-fondo)` en el `body`, y `var(--color-superficie)` en las tarjetas y las etiquetas, un blanco apenas distinto del fondo crema que las hace resaltar. El fondo también puede ser una imagen, con `background-image: url("img/papel.jpg")`, o un **degradado** (*gradient*), que CSS dibuja sin descargar nada: `background: linear-gradient(#fffaf5, #f6e9df)` pasa de un color a otro de arriba abajo. Una advertencia: si pones texto sobre una imagen o un degradado, el contraste cambia en cada punto, y es fácil que una parte deje de leerse. Rocío prefiere colores planos.

Las **esquinas redondeadas** salen de `border-radius`: el radio de un círculo imaginario en cada esquina. El botón y las tarjetas usan `var(--radio)`, que vale `0.75rem`. Las etiquetas de Habilidades usan `999px`: un radio enorme, más grande que media caja, que CSS recorta y que deja los extremos completamente redondos, como una píldora. Y el retrato usa `50%`: en un cuadrado, eso lo vuelve un círculo, sin recortar la imagen en ningún programa.

La **sombra** sale de `box-shadow`, con cuatro números: cuánto se corre a un lado, cuánto hacia abajo, cuánto se difumina y de qué color es. La del retrato es `0 0.5rem 1.5rem rgb(0 0 0 / 0.15)`: nada a los lados, medio rem hacia abajo, como si la luz viniera de arriba, bien difuminada y negra al 15 %. Una sombra suave separa la imagen del fondo sin que se note que hay una sombra. Las sombras muy oscuras o muy duras envejecen rápido.

```
.retrato {
  width: 16rem;
  border-radius: 50%;
  border: 4px solid var(--color-superficie);
  box-shadow: 0 0.5rem 1.5rem rgb(0 0 0 / 0.15);
}
```

*Diagrama: **Bordes redondeados y sombras.** A la izquierda, cuatro cajas con `border-radius` de `0`, `0.75rem` (el botón), `999px` (la píldora de las etiquetas) y `50%` (el círculo del retrato). A la derecha, el retrato con su sombra y la línea `box-shadow` descompuesta en sus cuatro partes, cada una con su color: el corrimiento a un lado, el corrimiento hacia abajo, el difuminado y el color casi transparente.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-4))

## Imágenes: formatos (JPEG, PNG, SVG, WebP, AVIF) y su peso

En casi cualquier página, las imágenes son lo que más pesa. Y el peso se paga: en tiempo de espera, en datos del plan de quien visita desde su teléfono y en la impresión de que tu página es lenta. Elegir bien el formato es la forma más barata de hacerla más rápida.

> **Imagínalo así.** Mandar una foto por correo postal se puede hacer de muchas formas. Puedes mandar el negativo original, que lo conserva todo y es enorme; una copia impresa de buena calidad; o una copia pequeña que ocupa un sobre normal. El destinatario, que la va a ver en un portarretrato chico, no nota la diferencia entre las dos últimas, pero el envío cuesta muy distinto.

Una imagen de mapa de bits es una cuadrícula de píxeles, y guardarla tal cual ocupa muchísimo. Por eso todos los formatos la **comprimen** (*compress*). Unos lo hacen **sin pérdida** (*lossless*): al abrirla se recupera cada píxel exacto. Otros **con pérdida** (*lossy*): descartan detalles que el ojo casi no ve, y a cambio pesan mucho menos. Cuánto se descarta lo decide la **calidad** (*quality*) con que la guardas, un número de 0 a 100.

Estos son los formatos que vas a usar:

- **JPEG** (*Joint Photographic Experts Group*, el comité que lo creó en 1992): con pérdida, hecho para fotos. Es el formato que guardan las cámaras y los teléfonos.
- **PNG** (*Portable Network Graphics*, gráficos de red portátiles, de 1996): sin pérdida y con transparencia. Ideal para capturas de pantalla y dibujos con pocos colores planos; muy pesado para fotos.
- **SVG** (*Scalable Vector Graphics*, gráficos vectoriales escalables): no guarda píxeles, sino formas descritas en texto, como «un círculo de radio 15 en tal punto». Se ve nítido a cualquier tamaño y pesa casi nada. Es el formato de los logotipos y los íconos; no sirve para fotos. Las figuras de este curso son SVG, y también el ícono que Rocío estrena en este capítulo para la pestaña del navegador, `img/favicon.svg`: un círculo con sus iniciales que pesa 220 bytes, enlazado en el `head` con `<link rel="icon">`.
- **WebP**, que Google presentó en 2010: con o sin pérdida y con transparencia. Hace lo mismo que JPEG y PNG con menos peso. Según MDN, funciona en las versiones actuales de todos los navegadores principales.
- **AVIF** (*AV1 Image File Format*, formato de imagen basado en el códec de video AV1, de 2019): el más reciente, y el que más comprime en calidades medias y bajas. Según MDN, funciona desde Chrome 85, Firefox 93 y Safari 16.1. Guardarlo es más lento que los otros.

Para saber cuánto cambia el peso, lo medimos. Tomamos el retrato de Rocío (`rocio.jpg`), lo redujimos a 400 × 400 píxeles, el tamaño que usa la página, y lo guardamos con Pillow 12.3, una biblioteca de Python para imágenes, en cada formato y en cinco calidades. Estos son los bytes de cada archivo:

| Formato | Calidad 20 | 40 | 60 | 80 | 95 |
|---|---|---|---|---|---|
| JPEG | 4.708 | 6.682 | 8.260 | 11.830 | 23.121 |
| WebP | 2.698 | 3.482 | 4.256 | 5.652 | 11.288 |
| AVIF | 1.953 | 2.919 | 4.393 | 7.096 | 13.414 |
| PNG (sin pérdida) | 70.659 |  |  |  |  |

Tres lecciones salen de la tabla. PNG pesa seis veces más que el JPEG con calidad 80: para una ilustración con degradados y fondo difuso, guardar cada píxel exacto es un lujo caro. WebP con calidad 80 pesa menos de la mitad que JPEG con calidad 80 y se ve igual. Y la «calidad» no se compara entre formatos: AVIF con 80 pesa más que WebP con 80, porque cada codificador usa su propia escala. Lo que se compara es el resultado a la vista. Pasar de 80 a 95 casi duplica el peso en los tres formatos sin que el ojo note la mejora.

*Diagrama: **Lo que pesa el retrato en cada formato.** Barras con el peso medido del retrato de 400 × 400 píxeles: PNG sin pérdida, 69,0 KB, muy por encima de todos; JPEG con calidad 80, 11,6 KB, y con 60, 8,1 KB; AVIF con 80, 6,9 KB, y con 60, 4,3 KB; WebP con 80, 5,5 KB, y con 60, 4,2 KB. A la derecha, para qué sirve cada formato, incluido SVG para logotipos e íconos.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-5))

> **Laboratorio interactivo: Báscula de imágenes: el retrato en cada formato y calidad, con su peso y cómo se ve**
>
> Elige un formato y mueve la calidad. Verás un acercamiento de un trozo del retrato tal como queda después de comprimirlo (los ojos, el borde del pelo y el sol), el peso medido de ese archivo y cuánto cambia frente al JPEG con calidad 80. Las barras de la derecha comparan las 16 variantes; toca una para verla. Busca la calidad más baja en la que todavía no notas los defectos.
>
> Medido de verdad, no simulado: el retrato de Rocío (`rocio.jpg`, reducido a 400 × 400 px) se guardó con Pillow en cada formato y calidad, y se contaron los bytes de cada archivo. A la izquierda ves un trozo de 120 × 120 px de cada archivo ya decodificado, ampliado 3 veces, para que se noten las marcas de la compresión.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-lab-2

Para convertir tus imágenes no hace falta instalar nada: **Squoosh** (`squoosh.app`), una aplicación web gratuita y de código abierto de Google, convierte una imagen a WebP, AVIF, JPEG o PNG, te deja mover la calidad mirando el resultado al lado del original y muestra el peso final. No pide cuenta, y la imagen no sale de tu computador: el trabajo se hace en tu navegador.

## Imágenes que se adaptan: `srcset`, `picture` y carga diferida

Elegir el formato es la mitad. La otra mitad es mandar **el tamaño justo**: un teléfono que muestra el retrato de 256 píxeles de ancho no necesita bajar uno de 800. Y mandar el formato más liviano que cada navegador entienda, con un respaldo para el que no. HTML tiene tres herramientas para eso, y las tres están en la carpeta de este capítulo.

La primera es el atributo **`srcset`**: una lista de archivos con su ancho real, para que el navegador elija. Va con **`sizes`**, que le dice cuánto va a medir la imagen en la página, porque cuando el navegador decide todavía no ha leído todo el CSS. El retrato de Rocío mide `16rem` de ancho, así que:

```
<picture>
  <source type="image/avif" srcset="img/rocio-400.avif 400w, img/rocio.avif 800w" sizes="16rem">
  <source type="image/webp" srcset="img/rocio-400.webp 400w, img/rocio.webp 800w" sizes="16rem">
  <img class="retrato" src="img/rocio-400.jpg" width="400" height="400"
       alt="Retrato de Rocío Andrade">
</picture>
```

`400w` quiere decir «este archivo mide 400 píxeles de ancho». Con eso, el navegador calcula: la imagen se verá de 16rem, que son 256 píxeles; en una pantalla normal le basta el de 400. En una **pantalla de alta densidad** (*high-density display*), como la de casi todos los teléfonos, cada píxel de CSS son dos o tres píxeles físicos, así que necesita 512 o más y baja el de 800. Tú das las opciones; el navegador elige según la pantalla de cada persona.

La segunda herramienta es el elemento **`picture`**, que envuelve varias **`source`** y un `img`. El navegador recorre las `source` en orden y usa la primera cuyo `type` entiende: si sabe leer AVIF, toma la primera; si no, prueba WebP; si no entiende ninguna, usa el `img` del final, el JPEG. El `img` no es opcional: es el que lleva el `alt`, el `width` y el `height`, y el que se muestra en el navegador más viejo. En `proyectos.html`, las tarjetas usan directamente `src="img/cuentos-del-rio-600.webp"`, sin `picture`: como todos los navegadores actuales leen WebP, para imágenes secundarias basta con eso.

Fíjate en `width="400" height="400"`. No fijan el tamaño en pantalla, que lo decide el CSS: le dicen al navegador la **proporción** de la imagen antes de que llegue. Así reserva el hueco justo, y el texto de abajo no salta cuando la imagen termina de bajar. En el CSS, `img { max-width: 100%; height: auto; }` hace que la imagen nunca se salga de su caja y conserve la proporción. Esos saltos se miden y cuentan para el rendimiento, como explica [Frontend, cap. 10](https://aaramirez.github.io/frontend/10-rendimiento.html).

La tercera herramienta es la **carga diferida** (*lazy loading*): `loading="lazy"` en un `img` le dice al navegador que no lo baje hasta que la persona se acerque a él al bajar por la página. La imagen destacada y las tres de `proyectos.html` lo llevan. El retrato no, y es a propósito: web.dev recomienda usar `loading="lazy"` solo en las imágenes que quedan fuera de la primera pantalla, porque diferir la que se ve al abrir solo la retrasa.

*Diagrama: **Cómo elige el navegador la imagen del retrato.** ① El formato: recorre las `source` y se queda con la primera que entiende, AVIF, después WebP, y si no, el JPEG del `img`. ② El tamaño: con `sizes="16rem"` sabe que la imagen medirá 256 píxeles; en una pantalla normal elige `rocio-400.avif` (4.579 bytes) y en una de alta densidad `rocio.avif` (7.302 bytes). ③ Cuándo bajarla: el retrato, que se ve al abrir, de inmediato; la imagen destacada, con `loading="lazy"`, cuando la persona se acerca. A la derecha, la regla de siempre: `width` y `height` en el `img` para reservar el hueco.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html#05-diagrama-6))

### Práctica (en la terminal): El peso de las imágenes antes y después de WebP y AVIF, en la pestaña Red

Vas a comparar lo que baja la página de Rocío en la carpeta del capítulo 4, solo con JPEG, y en la del capítulo 5, con `picture`. Para que la pestaña **Red** (*Network*) muestre los pesos como en un sitio publicado, sirves cada carpeta con el pequeño servidor que trae Python. Abre una terminal en la carpeta `pagina-personal` del proyecto:

```
# Windows
cd cap04_css_cascada_y_caja
python -m http.server 8000

# macOS y Linux
cd cap04_css_cascada_y_caja
python3 -m http.server 8000
```

1. Abre `http://localhost:8000` en Chrome o Edge y las herramientas con F12. En **Red**, marca **Inhabilitar caché** (*Disable cache*) y elige el filtro **Imagen** (*Img*). Recarga.
2. Anota el nombre y el tamaño de cada imagen. Baja hasta el final de la página y mira si aparece alguna más.
3. Detén el servidor con Ctrl+C, entra a `../cap05_texto_color_e_imagenes` con `cd` y vuelve a lanzar el mismo comando de `http.server`. Repite los pasos 1 y 2.
4. En Windows, si `python` no responde, prueba con `py` en su lugar. Si no tienes Python, abre `index.html` con doble clic y mira la columna **Tamaño** igual; o compara los pesos de los archivos de `img/` en el explorador de archivos.

**Qué observar:** con la carpeta del capítulo 4, el retrato es `rocio-400.jpg` (12.629 bytes, unos 12,3 kB). Con la del capítulo 5, Chrome baja `rocio-400.avif` (4.579 bytes): un tercio, con la misma imagen a la vista. En una pantalla de alta densidad, o con el zoom del navegador alto, puede elegir `rocio.avif` (7.302 bytes), y aun así pesa menos que el JPEG. La columna marca unos cientos de bytes más que el archivo por los encabezados de la respuesta. La imagen destacada aparece en la lista solo cuando bajas hacia ella, por su `loading="lazy"`; si tu ventana es muy alta, ya está a la vista y baja enseguida.

> **En la práctica.** **Las imágenes de un sitio de noticias.** Un periódico en línea publica cientos de fotos por día, y cada una se ve en la portada pequeña, en la nota a lo ancho y en las redes. Nadie las convierte a mano: cuando un editor sube la foto original, el sistema de publicación genera solo las variantes, varios anchos en AVIF, WebP y JPEG, y escribe el `picture` con su `srcset`. Muchos sitios delegan ese trabajo en una **red de entrega de contenidos** (*content delivery network*, CDN) con servicio de imágenes, que convierte y recorta al vuelo según el navegador que pide. Tu página no necesita nada de eso: con tres o cuatro imágenes, Squoosh y un `picture` escrito a mano llegas al mismo resultado.

## Lo que te llevas

**Definir el diseño con variables en un solo lugar.** La tipografía es casi invisible cuando está bien: una pila de fuentes del sistema o, como mucho, una o dos fuentes web en WOFF2 con `font-display: swap`; un tamaño en `rem`, un interlineado de 1,5 a 1,6 y líneas de unos 65 caracteres. Un color se puede escribir con nombre, en hexadecimal, `rgb`, `hsl` u `oklch`, que mide la luminosidad como el ojo; lo que importa es el contraste, al menos 4,5 a 1 para el texto. Guardar colores, fuentes y medidas en variables de `:root` hace que cambiar el diseño sea cambiar una línea, y que el tema oscuro sea solo otro juego de valores dentro de `prefers-color-scheme: dark`. `border-radius` y `box-shadow` dan la terminación. En imágenes, el formato pesa más que cualquier otra decisión: el retrato de Rocío medido aquí pasa de 69,0 KB en PNG a 11,6 KB en JPEG y a 5,5 KB en WebP con calidad 80. Con `picture`, `srcset` y `sizes`, cada navegador baja el formato y el tamaño que le sirve, y con `loading="lazy"` lo que está más abajo espera su turno. La página ya se ve como la de Rocío, pero todo sigue apilado de arriba abajo: el capítulo siguiente acomoda las cajas en filas, columnas y cuadrículas.

## Pruébate

### Pruébate

- **¿Por qué `font-family` lleva una lista de nombres y no uno solo?**
  Respuesta: Porque el navegador usa la primera fuente que tenga disponible; si no tiene ninguna, cae en la familia genérica del final (`serif`, `sans-serif` o `monospace`), y la página se sigue viendo bien.
- **¿Qué hace `font-display: swap` en una fuente web?**
  Respuesta: Muestra el texto de inmediato con la fuente de reserva y lo cambia por la fuente web cuando termina de bajar, en lugar de dejarlo invisible mientras llega.
- **El amarillo y el azul puros tienen la misma luminosidad en `hsl`. ¿Qué dice `oklch` y por qué importa?**
  Respuesta: `oklch` da 96,8 % al amarillo y 45,2 % al azul, como los percibe el ojo. Con una luminosidad pareja es más fácil armar paletas y temas que se vean equilibrados.
- **¿Por qué el tema oscuro de Rocío no tiene que tocar ninguna regla de la página?**
  Respuesta: Porque todas las reglas leen los colores con `var()`. El bloque `prefers-color-scheme: dark` solo redefine las variables de `:root`, y cada regla toma el valor nuevo.
- **¿Qué contraste tiene el texto suave de Rocío y por qué es un problema?**
  Respuesta: 3,1 a 1 sobre el fondo crema, por debajo del 4,5 a 1 que piden las pautas para el texto normal: quien ve poco o lee al sol no lo distingue bien. El capítulo 8 lo corrige.
- **El navegador entiende AVIF y la pantalla es de alta densidad. ¿Qué archivo del retrato baja?**
  Respuesta: `rocio.avif`, el de 800 píxeles: toma la primera `source` cuyo tipo entiende y, como la imagen se verá de 256 píxeles CSS con dos píxeles físicos por cada uno, necesita más de 400.
- **¿Por qué el retrato no lleva `loading="lazy"` y la imagen destacada sí?**
  Respuesta: El retrato se ve apenas abre la página y diferirlo solo lo retrasaría; la destacada está más abajo y puede esperar a que la persona se acerque.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las fuentes variables (*variable fonts*) y cómo reemplazan varios archivos de una misma familia por uno solo?
   Pista: busca «variable fonts font-variation-settings MDN».
2. ¿Qué es un subconjunto de fuente (*font subsetting*) y cuánto ahorra quitarle a una fuente los caracteres que no usas?
   Pista: busca «unicode-range subsetting web fonts».
3. ¿Qué es la gama de colores P3 (*Display P3*) y por qué `oklch` puede pedir colores que una pantalla común no muestra?
   Pista: busca «display-p3 wide gamut CSS color».
4. ¿Cómo funciona por dentro la compresión con pérdida de JPEG y de dónde salen los bloques de 8 × 8 píxeles?
   Pista: busca «JPEG discrete cosine transform 8x8 blocks».
5. ¿Qué es JPEG XL y en qué situación está su soporte en los navegadores?
   Pista: busca «JPEG XL browser support».
6. ¿Qué son los atributos `decoding` y `fetchpriority` de una imagen?
   Pista: busca «fetchpriority high LCP image».

## Para saber más

### Para saber más

- [Color, en Learn CSS de web.dev](https://web.dev/learn/css/color) · las notaciones de color de CSS, con ejemplos, en inglés
- [Typography, en Learn CSS de web.dev](https://web.dev/learn/css/typography) · tamaño, interlineado, medida y fuentes web, en inglés
- [oklch() en MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/oklch) · la notación, sus tres valores y el soporte en los navegadores, en inglés
- [Tipos y formatos de imagen en MDN](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types) · JPEG, PNG, SVG, WebP y AVIF, con el soporte de cada uno, en inglés
- [Responsive images, en Learn Responsive Design de web.dev](https://web.dev/learn/design/responsive-images) · srcset, sizes, picture y carga diferida, en inglés
- [Squoosh](https://squoosh.app) · convierte y comprime imágenes en tu navegador, sin cuenta

---

# Maquetación con Flexbox y Grid

*Tu página ya tiene letra, colores e imágenes livianas, pero todo está apilado de arriba abajo: la marca encima del menú, el retrato encima del texto, una tarjeta debajo de otra. Este capítulo acomoda las cajas. Flexbox ordena una fila o una columna, como la cabecera y las etiquetas; Grid dibuja una cuadrícula de filas y columnas, como la presentación y la galería de proyectos. Y position resuelve lo que se sale de la cuadrícula, como los puntos de la línea de tiempo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html.

## Cómo se maquetaba antes: tablas y `float`

Abre `index.html` de la carpeta `cap05_texto_color_e_imagenes/`. Todo se ve bien, pero en una sola columna: la marca «Rocío Andrade» arriba y el menú debajo, el retrato encima de su nombre, Habilidades encima de Formación. Así acomoda el navegador las cajas de bloque cuando nadie le dice otra cosa, como viste en el capítulo 4: una debajo de otra. La **maquetación** (*layout*) es decidir dónde va cada caja, y es lo que hace este capítulo. Al terminar, tu página se verá como la de `cap06_flexbox_y_grid/`, y la única diferencia entre las dos carpetas estará en `css/estilos.css`.

> **Imagínalo así.** Arreglar una vitrina con lo que hay a mano es posible: una caja de zapatos para levantar un producto, cinta para que otro no se caiga. Funciona, pero cualquier cambio desarma todo. Un mueble con estantes y separadores ajustables hace lo mismo sin trucos, y cuando llega mercancía nueva se mueve un estante. La historia de la maquetación en la web es el paso de la cinta al mueble.

En los años noventa, CSS casi no existía, y la única forma de poner dos cosas lado a lado era una **tabla** (`table`): una tabla invisible, sin bordes, con una celda para el menú y otra para el contenido. Funcionaba, pero era mentir con el marcado: el HTML decía «esto es una tabla de datos», y un lector de pantalla anunciaba filas y columnas donde solo había una página. Ya viste en el capítulo 3 por qué importa que cada etiqueta diga lo que es.

En los años 2000 llegó el turno de **`float`**, una propiedad pensada para que el texto rodee una imagen, como en una revista. Si a la caja del menú le ponías `float: left`, el contenido se acomodaba a su lado. Durante una década, casi todos los sitios se armaron así, con trucos para cosas que parecían simples: que dos columnas llegaran a la misma altura o que el pie no se metiera debajo de una caja flotante (el famoso *clearfix*). `float` sigue sirviendo para lo que nació, el texto alrededor de una imagen, y para nada más.

Las dos herramientas de hoy se pensaron para maquetar. **Flexbox** tuvo su primera versión candidata a estándar en 2012, y **Grid** llegó a los navegadores principales en 2017. Hoy funcionan en todos, y con ellas el HTML queda semántico y el CSS decide filas, columnas y alturas.

*Diagrama: **Tres épocas de la maquetación.** A la izquierda, una tabla invisible de los años noventa: celdas para la cabecera, el menú, el contenido y el pie, y el marcado que dice «tabla» cuando no lo es. En el centro, `float`: cajas que flotan a un lado, columnas de distinta altura y un hueco que hay que limpiar con trucos. A la derecha, Flexbox para la fila de la cabecera y Grid para las columnas: herramientas hechas para eso.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-1))

## Flexbox: el eje principal y el eje cruzado

Empecemos por la cabecera. Rocío quiere su nombre a la izquierda y el menú a la derecha, en la misma fila. Es un problema de **una dimensión**: ordenar cajas a lo largo de una línea. Para eso está el **modelo de caja flexible** (*flexible box layout*), Flexbox para los amigos.

> **Imagínalo así.** Piensa en una repisa con libros. Puedes ponerlos todos contra la izquierda, todos en el centro o repartidos con el mismo espacio entre ellos; y puedes decidir si se apoyan abajo, si cuelgan de arriba o si se estiran hasta tocar el estante de encima. La repisa es el contenedor; los libros, las cajas. Y si giras la repisa y la pones vertical, las mismas reglas valen de arriba abajo.

Flexbox se activa en el **contenedor** (*flex container*), no en las cajas: con `display: flex`, sus hijos directos pasan a ser **elementos flexibles** (*flex items*) y se ponen en fila. Eso solo ya cambia mucho. La cabecera de Rocío tiene dos hijos, la marca y el `nav`:

```
.cabecera {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--espacio);
}
```

Todo en Flexbox gira alrededor de dos ejes. El **eje principal** (*main axis*) es la dirección en que se ponen las cajas; por defecto, de izquierda a derecha. El **eje cruzado** (*cross axis*) es el perpendicular, de arriba abajo. La propiedad `flex-direction` elige el eje principal: `row` (fila, la opción por defecto), `column` (columna), y sus versiones al revés, `row-reverse` y `column-reverse`. Al cambiar la dirección, los dos ejes giran juntos, y todas las demás propiedades los siguen.

Hay un detalle que confunde al principio: «izquierda a derecha» vale para idiomas como el español. En árabe o hebreo, que se escriben de derecha a izquierda, `row` empieza a la derecha. Por eso Flexbox habla de **inicio** y **fin** (`flex-start`, `flex-end`), no de izquierda y derecha.

*Diagrama: **Los dos ejes de Flexbox.** A la izquierda, un contenedor con `flex-direction: row`: tres etiquetas en fila, el eje principal en azul de izquierda a derecha, con su inicio y su fin, y el eje cruzado en verde de arriba abajo. A la derecha, el mismo contenedor con `flex-direction: column`: las etiquetas apiladas y los dos ejes girados. Abajo, qué propiedad mueve cada eje: `justify-content` el principal y `align-items` el cruzado.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-2))

## Alinear, distribuir y repartir el espacio con `flex`

Con las cajas en fila, falta decidir dónde se ubican. Tres propiedades del contenedor y una de las cajas lo resuelven casi todo.

**`justify-content`** reparte el espacio libre a lo largo del eje principal. `flex-start` junta todo al inicio, `center` en el medio y `flex-end` al final. `space-between` pega la primera caja al inicio y la última al fin, y reparte el resto entre ellas: es la línea que pone la marca de Rocío a la izquierda y el menú a la derecha. `space-around` le da a cada caja el mismo margen a los dos lados, y `space-evenly` deja todos los huecos iguales, también los de los bordes.

**`align-items`** ubica las cajas en el eje cruzado. Por defecto vale `stretch`: cada caja se estira hasta la altura de la fila. `center` las centra, que es lo que usa la cabecera para que la marca, con letra más grande, quede alineada con el menú. También están `flex-start`, `flex-end` y `baseline`, que alinea la línea base del texto de cada caja.

**`flex-wrap`** decide qué pasa cuando las cajas no caben. Con `nowrap`, la opción por defecto, todas van en una línea aunque se aprieten o se salgan. Con `wrap`, las que no caben pasan a la línea siguiente. Las etiquetas de Habilidades lo usan: cinco píldoras de distinto ancho que se acomodan en las líneas que hagan falta. Y **`gap`** pone un hueco fijo entre las cajas, sin sumar margen en los bordes.

```
.etiquetas {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

La propiedad que va **en las cajas** es **`flex`**, y decide quién se queda con el espacio libre. Con `flex: none`, la caja mide lo que su contenido. Con `flex: 1`, crece para llenar el espacio que sobra. Si una caja tiene `flex: 1` y otra `flex: 2`, el espacio se reparte en tres partes: una para la primera y dos para la segunda. Es la forma de decir «el buscador ocupa todo lo que deja libre el botón», sin calcular anchos. Cuando una caja crece, `justify-content` deja de notarse: ya no queda espacio libre que repartir.

*Diagrama: **Los valores de `justify-content` y el reparto con `flex`.** Seis filas con las mismas tres cajas: `flex-start`, `center`, `flex-end`, `space-between` (la cabecera de Rocío), `space-around` y `space-evenly`, cada una con su espacio libre en otro lugar. Abajo, dos filas con `flex`: una caja con `flex: 1` que se estira hasta llenar la fila, y dos cajas con `flex: 1` y `flex: 2` que se reparten el espacio en una parte y dos partes.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-3))

> **Laboratorio interactivo: Editor visual de Flexbox: cambia dirección, alineación y reparto y mira moverse las cajas**
>
> Las cajas son las cinco etiquetas de Habilidades o las dos de la cabecera de Rocío, dentro de un contenedor con `display: flex`. Cambia `flex-direction` y mira girar los ejes; prueba cada valor de `justify-content` y `align-items`; achica el contenedor y compara `nowrap` con `wrap`; dale `flex: 1` a la caja resaltada. Debajo aparece el CSS que resulta, listo para copiar.
>
> Las cajas son los elementos de la página de Rocío y el recuadro punteado es su contenedor con `display: flex`. Lo que cambias se aplica con CSS de verdad: el navegador acomoda las cajas.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-lab-1

### Práctica (en el navegador): El editor de Flexbox de las herramientas del navegador

Chrome y Edge traen un editor de Flexbox con botones. Vas a usarlo sobre la cabecera de Rocío. Necesitas la carpeta `cap06_flexbox_y_grid/` del proyecto.

1. Abre `index.html` y haz clic derecho sobre «Rocío Andrade», arriba a la izquierda. Elige **Inspeccionar**.
2. En el panel **Elementos** (*Elements*), sube un nivel hasta `<header class="cabecera">`. A su lado verás una insignia que dice `flex`. Haz clic en ella: la página dibuja el contorno del contenedor y de sus dos cajas.
3. En el panel **Estilos** (*Styles*), busca la regla `.cabecera`. Junto a `display: flex` hay un botón pequeño con un ícono de cuadrícula: es el editor de Flexbox. Ábrelo.
4. Prueba los botones de `justify-content` uno por uno y mira la página. Después prueba `flex-direction: column`.
5. Deja la combinación que más te guste y mira cómo cambió la regla en **Estilos**. Selecciona las líneas nuevas y cópialas.
6. Recarga la página.

**Qué observar:** cada botón cambia una línea de CSS y la página se reacomoda al instante. Con `column`, la marca y el menú se apilan como en la carpeta del capítulo 5, y `justify-content` pasa a mover las cajas de arriba abajo, porque el eje principal giró. Las líneas copiadas son CSS normal: podrías pegarlas en `css/estilos.css`. Al recargar, todo vuelve a su lugar, porque los cambios solo existían en tu navegador. Firefox tiene una herramienta parecida en su inspector, con su propia insignia `flex`.

## Grid: filas, columnas y huecos

Flexbox ordena una línea. Pero la presentación de Rocío es otra cosa: el retrato en una columna y su nombre, su oficio y su botón en otra, alineados. Y la galería de proyectos son tarjetas en filas y columnas a la vez. Son problemas de **dos dimensiones**, y para eso está el **diseño de cuadrícula** (*grid layout*), Grid.

> **Imagínalo así.** Una hoja de cálculo tiene filas y columnas numeradas, y una celda se nombra por su fila y su columna. Si quieres un título que ocupe tres columnas, combinas tres celdas. Grid es eso para tu página: dibujas la cuadrícula en el contenedor y después dices qué caja ocupa qué celdas.

Como en Flexbox, se activa en el contenedor, con `display: grid`. Después se dibujan las columnas con **`grid-template-columns`** y, si hace falta, las filas con **`grid-template-rows`**: una medida por cada **pista** (*track*), es decir, por cada columna o fila. La presentación de Rocío tiene dos columnas:

```
.presentacion {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: calc(var(--espacio) * 2);
  align-items: center;
}
```

`auto` hace que la primera columna mida lo que mide su contenido, el retrato de 16rem. `1fr` le da a la segunda todo lo que sobra; en la sección siguiente verás qué es `fr`. Las cajas hijas se ubican solas, una por **celda** (*cell*), en orden: el `picture` en la primera, el bloque de texto en la segunda. `gap` pone el hueco entre columnas y filas, y `align-items: center` centra el texto a la altura del retrato. Habilidades y Formación usan la misma idea con dos columnas iguales, `1fr 1fr`, dentro de `.dos-columnas`.

Entre pista y pista hay **líneas** (*grid lines*), numeradas desde 1. Una cuadrícula de tres columnas tiene cuatro líneas verticales: la 1 a la izquierda de todo y la 4 a la derecha. Con ellas, una caja puede ocupar más de una celda: `grid-column: 2 / 4` quiere decir «de la línea 2 a la línea 4», dos columnas. También se cuenta desde el final con números negativos: `-1` es siempre la última línea, así que `grid-column: 1 / -1` ocupa todo el ancho, sin importar cuántas columnas haya. Varias celdas juntas forman un **área** (*grid area*).

*Diagrama: **Las partes de una cuadrícula.** Tres columnas y tres filas con huecos entre ellas. Arriba, las líneas verticales numeradas de 1 a 4; abajo, las mismas contadas desde el final, de -4 a -1; a la izquierda, las horizontales. En color, una celda (fila 1, columna 1), una pista (la columna 1 entera), un área que va de la línea 2 a la 4 en columnas y en filas, y el hueco que pone `gap`. A la derecha, el CSS de la cuadrícula y del área.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-4))

### Práctica (en el navegador): Las insignias `grid` y la superposición de la cuadrícula

Vas a ver la cuadrícula de la presentación de Rocío dibujada encima de la página, con sus líneas numeradas, y después la de los proyectos. Usa la carpeta `cap06_flexbox_y_grid/`.

1. Abre `index.html`, haz clic derecho sobre el nombre «Rocío Andrade» grande y elige **Inspeccionar**.
2. En **Elementos**, sube hasta `<section class="presentacion">` y haz clic en su insignia `grid`. La página dibuja la cuadrícula encima: las dos columnas, el hueco rayado y los números de las líneas.
3. Abre la pestaña **Diseño** (*Layout*), junto a **Estilos** y **Calculado**. En **Configuración de superposición** (*Overlay display settings*), activa y desactiva **Mostrar números de línea** (*Show line numbers*) y **Mostrar tamaños de pista** (*Show track sizes*).
4. Con los tamaños de pista visibles, cambia el ancho de la ventana del navegador y mira cómo cambian los números.
5. Abre `proyectos.html`, inspecciona una tarjeta y activa la insignia `grid` de `<ul class="proyectos">`. Achica la ventana hasta que la tercera tarjeta baje.

**Qué observar:** la primera columna de la presentación mide siempre 256 px, el retrato, y la segunda cambia con la ventana: es la que tiene `1fr`. Las líneas van del 1 al 3, y también aparecen los negativos. En proyectos, las columnas se reducen de tres a dos, y a una, sin ninguna consulta de medios; los tamaños de pista muestran que todas las columnas miden lo mismo. Fíjate también en lo que falla: si la ventana es angosta, la presentación no cambia a una columna y el texto queda apretado contra el retrato. Eso lo arregla el capítulo 7.

## Áreas con nombre y `fr`

La unidad **`fr`** (*fraction*, fracción) es una parte del espacio que queda libre. El navegador primero resta lo que tiene medida fija y los huecos, y reparte el resto entre las `fr`. Con `grid-template-columns: 16rem 1fr 1fr` en un contenedor de 960 píxeles y huecos de 16, la primera columna toma 256 píxeles, los dos huecos 32, y quedan 672 que se dividen en dos partes de 336. Con `1fr 2fr`, la segunda columna recibe el doble que la primera. Es el mismo reparto que `flex: 1` y `flex: 2`, aplicado a columnas.

Con los números de línea se puede ubicar todo, pero hay una forma más fácil de leer: ponerle **nombre a las áreas**. Con `grid-template-areas`, dibujas la cuadrícula con palabras, una línea entre comillas por cada fila, y después cada caja dice en qué área va con `grid-area`:

```
body {
  display: grid;
  grid-template-columns: 16rem 1fr 1fr;
  grid-template-areas:
    "cabecera    cabecera    cabecera"
    "retrato     texto       texto"
    "experiencia experiencia experiencia"
    "habilidades formacion   formacion"
    "pie         pie         pie";
  gap: 1rem;
}
.retrato { grid-area: retrato; }
```

El texto es un dibujo de la página: quien lo lee ve dónde va cada cosa sin hacer cuentas. Un punto (`.`) deja una celda vacía. Y hay una regla que el navegador hace cumplir: **cada área tiene que ser un rectángulo**. Si dibujas una L, la declaración entera no vale, el navegador la descarta y las cajas se acomodan solas, una por celda. Rocío no usa áreas con nombre en su página, porque con dos cuadrículas pequeñas le basta `grid-template-columns`; pero en una página con más regiones son la forma más clara, y en el capítulo 7 sirven para cambiar la maquetación entera según el ancho cambiando solo el dibujo.

*Diagrama: **Áreas con nombre y `fr`.** ① El texto de `grid-template-areas` con las cinco filas de la página de Rocío, cada nombre de un color. ② El mismo dibujo convertido en la página: cada nombre ocupa su rectángulo. ③ Cómo se reparte el ancho con `16rem 1fr 1fr` en 960 píxeles: 256 para el retrato y 336 para cada `fr`. ④ La cuadrícula de proyectos con `repeat(auto-fit, minmax(16rem, 1fr))`: tres tarjetas por fila en una pantalla ancha y dos en una más angosta, sin consultas de medios.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-5))

> **Laboratorio interactivo: Editor visual de Grid: dibuja las áreas de la página personal y mira el CSS que resulta**
>
> Un tablero de tres columnas y cinco filas. Elige un área de la página de Rocío (cabecera, retrato, texto, experiencia, habilidades, formación o pie) y pinta celdas; a la derecha, la vista previa se acomoda con `grid-template-areas` de verdad, y abajo aparece el CSS. Cambia el ancho de las columnas, prueba el ejemplo en forma de L y mira qué hace el navegador cuando un área no es un rectángulo.
>
> Elige un área de la página de Rocío y haz clic en las celdas del tablero para pintarla. Cada área debe ser un rectángulo. La vista previa usa `grid-template-areas` de verdad: si el texto no es válido, el navegador lo descarta y verás las cajas acomodarse solas, una por celda.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-lab-2

## `gap`, y cuándo usar Flexbox y cuándo Grid

**`gap`** ya apareció varias veces: pone un hueco entre filas y columnas, en Grid y en Flexbox, y nunca en los bordes de afuera. Con un valor, el mismo hueco en las dos direcciones; con dos, primero el de las filas y después el de las columnas. `.dos-columnas` usa `gap: 0 calc(var(--espacio) * 2)`: nada entre filas y dos espacios entre columnas. Antes de `gap` se usaban márgenes en cada caja, y siempre sobraba uno en la última.

La galería de proyectos tiene la línea más útil del capítulo:

```
.proyectos {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: calc(var(--espacio) * 1.5);
}
```

Léela de adentro hacia afuera. `minmax(16rem, 1fr)` dice «cada columna mide como mínimo 16rem y como máximo una parte del espacio». `repeat(auto-fit, …)` dice «pon tantas columnas como quepan». En una pantalla ancha caben tres de al menos 16rem; en una más angosta, dos, y la tercera tarjeta baja sola; y las columnas que quedan se estiran para llenar el ancho. Una sola regla, y la galería se adapta sin ninguna consulta de medios.

¿Y cuándo usar cada una? La regla corta es: **Flexbox para una dimensión, Grid para dos.** Si las cajas van en una línea y cada una mide según su contenido (un menú, una fila de botones, las etiquetas, la marca y el menú), es Flexbox: el contenido manda. Si quieres filas y columnas alineadas entre sí (la presentación, una galería, la página entera), es Grid: la cuadrícula manda. Se combinan sin problema: en la página de Rocío, la cabecera es Flexbox, y adentro el menú es otro Flexbox; la presentación es Grid, y adentro el texto es un bloque normal.

## Posicionamiento: `relative`, `absolute`, `fixed` y `sticky`

Flexbox y Grid acomodan cajas en su flujo. A veces hace falta lo contrario: sacar una caja del flujo y ponerla en un punto exacto, encima de otras. Para eso está **`position`**, con cinco valores.

> **Imagínalo así.** En una pizarra de corcho, los papeles se pegan uno al lado del otro: ese es el flujo. Pero de vez en cuando clavas una chinche de color en la esquina de un papel para marcarlo. La chinche no ocupa lugar en la fila de papeles: está encima, y su posición se mide desde el papel en que la clavaste.

- **`static`** es el valor por defecto: la caja sigue el flujo y las propiedades `top`, `left`, `right` y `bottom` no hacen nada.
- **`relative`** corre la caja desde su lugar normal, pero el hueco que ocupaba queda reservado, así que nada se mueve a su alrededor. Su uso más común es otro: convertir a la caja en la **referencia** de sus hijos con `absolute`.
- **`absolute`** saca la caja del flujo, como si no ocupara lugar, y la ubica respecto del **ancestro posicionado** más cercano, el primero hacia arriba que tenga un `position` distinto de `static`.
- **`fixed`** la ubica respecto de la ventana: no se mueve cuando la persona baja por la página. Es el botón de chat de la esquina de muchos sitios.
- **`sticky`** se comporta normal hasta que, al desplazarse, la caja toca el borde que le indiques (por ejemplo `top: 0`), y ahí se queda pegada. Es lo que hace que el encabezado de una tabla larga siga a la vista.

La línea de tiempo de Rocío es la chinche en el corcho. Cada trabajo es un `li` con `position: relative`, y el punto de color es un **seudoelemento** (*pseudo-element*), `::before`, una caja que CSS crea sin que exista en el HTML. El punto tiene `position: absolute` y se ubica con `left` y `top` respecto de su `li`, justo encima de la línea vertical:

```
.linea-de-tiempo li { position: relative; padding-bottom: 1.5rem; }

.linea-de-tiempo li::before {
  content: "";
  position: absolute;
  left: calc(-1.25rem - 9px);
  top: 0.4rem;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: var(--color-acento);
}
```

`left: calc(-1.25rem - 9px)` lo lleva hacia la izquierda: 1,25rem, el relleno de la lista, y 9 píxeles más, la mitad del punto (7,5) y la mitad de la línea de 3 píxeles (1,5), para que quede centrado sobre ella. Si quitas el `position: relative` del `li`, los tres puntos se miden desde el siguiente ancestro posicionado y, como no hay ninguno, desde la página: se amontonan en la esquina de arriba, casi fuera de la pantalla, lejos de su trabajo. Pruébalo en Elementos desmarcando esa línea en **Estilos**.

`position` es una herramienta de precisión, no de maquetación. Si te encuentras posicionando con `absolute` las columnas de una página, vuelve a Grid: una caja absoluta no le avisa a nadie cuánto mide, y el texto que tiene alrededor no se aparta.

*Diagrama: **Los cinco valores de `position`.** De izquierda a derecha: `static`, las cajas una debajo de otra; `relative`, una caja corrida con su hueco original punteado; `absolute`, la línea de tiempo de Rocío, con cada punto medido desde su `li`; `fixed`, un botón de chat quieto en la esquina de la ventana; `sticky`, un encabezado pegado arriba mientras el resto se desplaza. Abajo, el CSS del punto de la línea de tiempo, con `position: relative` en el `li` y `position: absolute` en el `::before`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html#06-diagrama-6))

> **En la práctica.** **Un panel con barra lateral.** Los paneles de administración de casi cualquier servicio en línea, la tienda, el banco o el correo, tienen la misma forma: una cabecera arriba, una barra lateral con el menú a la izquierda y el contenido en el resto. Hoy se arma con unas pocas líneas de Grid, `grid-template-columns: 15rem 1fr` y un par de áreas con nombre, y la cabecera de arriba es un Flexbox con el logotipo a un lado y el usuario al otro. Si la barra lateral tiene que seguir a la vista mientras el contenido baja, lleva `position: sticky; top: 0`. Antes de 2017, esa misma pantalla exigía `float`, alturas calculadas y a veces JavaScript para igualar las columnas.

## Lo que te llevas

**Flexbox para una dimensión, Grid para dos.** Antes se maquetaba con tablas invisibles y con `float`, dos trucos que el CSS de hoy ya no necesita. Flexbox ordena cajas en una línea: el contenedor lleva `display: flex`, `flex-direction` elige el eje principal, `justify-content` reparte el espacio en ese eje, `align-items` ubica las cajas en el cruzado, `flex-wrap` deja pasar de línea y `flex` en las cajas decide quién crece. Grid dibuja filas y columnas: `grid-template-columns` define las pistas, las líneas se numeran desde 1 (y desde -1 al final), `fr` reparte el espacio que sobra y `grid-template-areas` dibuja la página con palabras, siempre en rectángulos. `gap` separa sin márgenes, y `repeat(auto-fit, minmax(16rem, 1fr))` arma una galería que se adapta sola. `position` saca una caja del flujo: `absolute` se mide desde el ancestro con `relative`, como los puntos de la línea de tiempo, `fixed` desde la ventana y `sticky` se pega al desplazarse. La página de Rocío ya tiene su forma en una pantalla ancha; en un teléfono, sus columnas fijas se aprietan, y eso es lo que resuelve el capítulo siguiente.

## Pruébate

### Pruébate

- **¿Por qué se dejó de maquetar con tablas?**
  Respuesta: Porque el marcado decía «tabla de datos» cuando no lo era: los lectores de pantalla anunciaban filas y columnas sin sentido, y cualquier cambio de diseño obligaba a rehacer el HTML.
- **La cabecera de Rocío tiene `flex-direction: row` y `justify-content: space-between`. Si cambias a `column`, ¿qué mueve ahora `justify-content`?**
  Respuesta: Mueve las cajas de arriba abajo, porque el eje principal giró y pasó a ser vertical; `justify-content` siempre trabaja sobre el eje principal.
- **¿Qué hace `flex-wrap: wrap` en las etiquetas de Habilidades?**
  Respuesta: Deja que las etiquetas que no caben en la línea pasen a la siguiente, en lugar de apretarse o salirse del contenedor.
- **En una cuadrícula de cuatro columnas, ¿qué ocupa `grid-column: 1 / -1`?**
  Respuesta: Todo el ancho: va de la primera línea a la última, sin importar cuántas columnas haya.
- **Con `grid-template-columns: 200px 1fr 3fr` en un contenedor de 1.000 píxeles sin huecos, ¿cuánto mide cada columna?**
  Respuesta: 200, 200 y 600 píxeles: después de restar los 200 fijos quedan 800, que se reparten en cuatro partes de 200, una para la segunda columna y tres para la tercera.
- **¿Por qué el navegador descarta un `grid-template-areas` con un área en forma de L?**
  Respuesta: Porque cada área con nombre tiene que ser un rectángulo; si no lo es, la declaración entera no es válida y las cajas se acomodan solas, una por celda.
- **¿Qué pasa con los puntos de la línea de tiempo si quitas `position: relative` del `li`?**
  Respuesta: Se miden desde el siguiente ancestro posicionado y, como no hay ninguno, desde la página: los tres quedan uno encima de otro en la esquina de arriba, lejos de su trabajo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `subgrid` y qué problema resuelve cuando las tarjetas de una cuadrícula tienen títulos de distinto largo?
   Pista: busca «CSS subgrid card alignment».
2. ¿En qué se diferencian `auto-fit` y `auto-fill` cuando hay menos tarjetas que columnas posibles?
   Pista: busca «auto-fit vs auto-fill grid».
3. ¿Qué hace la propiedad `order` en Flexbox y en Grid, y por qué puede confundir a quien navega con el teclado?
   Pista: busca «CSS order property accessibility reading order».
4. ¿Qué es un contexto de apilamiento (*stacking context*) y por qué un `z-index` muy alto a veces no pone una caja encima de otra?
   Pista: busca «stacking context z-index MDN».
5. ¿Qué es la colocación automática densa (`grid-auto-flow: dense`) de Grid y cuándo se usa?
   Pista: busca «grid-auto-flow dense masonry».

## Para saber más

### Para saber más

- [Conceptos básicos de Flexbox en MDN](https://developer.mozilla.org/es/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox) · los dos ejes, el contenedor y los elementos flexibles
- [Conceptos básicos de Grid en MDN](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout) · pistas, líneas, celdas, áreas y la unidad fr
- [Grid, en Learn CSS de web.dev](https://web.dev/learn/css/grid) · Grid de principio a fin, con auto-fit y áreas con nombre, en inglés
- [Inspect CSS grid, en la documentación de Chrome DevTools](https://developer.chrome.com/docs/devtools/css/grid) · las insignias, la superposición y la pestaña Diseño, en inglés
- [Flexbox Froggy](https://flexboxfroggy.com/#es) · un juego gratuito, sin cuenta, para practicar las propiedades de Flexbox

---

# Diseño adaptable y unidades

*Tu página personal ya tiene columnas, una cuadrícula de proyectos y una línea de tiempo. En una pantalla grande se ve bien. En un teléfono, el retrato y el texto se aprietan en dos columnas angostas y el título no cabe. Este capítulo hace que una sola página se vea bien en cualquier ancho: la etiqueta que le dice al teléfono que no finja ser una computadora, las unidades que crecen con la letra del lector, el CSS que empieza por el teléfono y agrega columnas cuando sobra espacio, los títulos que crecen solos con clamp y las tarjetas de proyectos que se acomodan según su propio ancho.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html.

Al terminar el [capítulo 6](https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html), la página de Rocío Andrade tiene la presentación en dos columnas (el retrato a la izquierda y el texto a la derecha), la experiencia como una línea de tiempo y los proyectos en una cuadrícula. En la pantalla de una computadora se ve ordenada. Ábrela en un teléfono y el problema salta a la vista: las dos columnas siguen ahí, cada una más angosta que un dedo, y el nombre «Rocío Andrade» se sale por el borde.

> **Imagínalo así.** Piensa en el agua y los recipientes. El agua no tiene una forma propia: toma la del vaso, la de la jarra o la de la botella donde la sirvas. Una página adaptable se parece al agua. No se diseña una página para el teléfono y otra para la computadora: se escribe una sola, con reglas que le dicen cómo acomodarse al recipiente que le toque.

Esa idea se llama **diseño adaptable** (*responsive web design*, a veces traducido como diseño web responsivo): una sola página, con un solo HTML, que cambia su maquetación según el espacio disponible. El nombre lo puso Ethan Marcotte en un artículo de 2010 en la revista *A List Apart*. Sus tres ingredientes siguen vigentes: medidas flexibles, imágenes flexibles y consultas de medios. Las imágenes flexibles ya las tienes desde el [capítulo 5](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html) (`img { max-width: 100%; }` y `srcset`). Este capítulo agrega lo demás, en la carpeta `cap07_diseno_adaptable/` del proyecto.

## La etiqueta `viewport`

Cuando salieron los primeros teléfonos con navegador completo, casi ninguna página estaba hecha para una pantalla de 320 píxeles. Si el teléfono dibujaba esas páginas con su ancho real, todo se rompía. La solución de los fabricantes fue fingir: el navegador del teléfono dibuja la página como si la pantalla midiera unos 980 píxeles de ancho y después la encoge entera para que quepa. Las páginas viejas se veían completas, aunque diminutas, y la persona hacía zoom con los dedos para leer.

Ese ancho fingido es el **viewport de diseño** (*layout viewport*, la ventana sobre la que el navegador maqueta la página). El truco que salvó a las páginas viejas arruina a las nuevas: si el navegador maqueta a 980 píxeles, tu CSS cree que está en una pantalla grande y nunca activa lo que preparaste para el teléfono.

Para apagar el truco basta una línea en el `head` de cada página:

```
<meta name="viewport" content="width=device-width, initial-scale=1">
```

`width=device-width` le pide al navegador que el viewport mida lo que mide la pantalla, en píxeles de CSS. `initial-scale=1` dice que la página empiece sin zoom. Es la única etiqueta nueva de este capítulo en el HTML: está en `index.html`, `proyectos.html` y `contacto.html`.

*Diagrama: **Sin `viewport` y con `viewport`.** Dos teléfonos de 390 px de ancho, lado a lado. En el de la izquierda, sin la etiqueta, el navegador maqueta la página de Rocío a 980 px (se ve el recuadro punteado de ese ancho) y la encoge al 40 %: la página entera cabe, pero la letra de 17 px se ve de unos 7 px y hay que hacer zoom para leer. En el de la derecha, con `width=device-width`, el viewport mide 390 px: la página se maqueta en una columna, la letra se ve de su tamaño y el CSS del teléfono se activa. Abajo, la etiqueta completa.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-1))

Un **píxel de CSS** (*CSS pixel*) no es un punto de la pantalla. Un teléfono de 390 píxeles de CSS tiene en realidad más de 1.000 puntos físicos de ancho: cada píxel de CSS se dibuja con varios. Por eso el texto se ve nítido. Para escribir CSS, solo importan los píxeles de CSS.

Hay una trampa que conviene conocer porque aparece en muchas páginas copiadas: agregar `maximum-scale=1` o `user-scalable=no` a esa etiqueta. Las dos impiden que la persona agrande la página con los dedos. Quien ve poco depende de ese zoom, y las pautas de accesibilidad piden que el texto se pueda agrandar al doble sin perder contenido (lo verás en el [capítulo 8](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html)). Por eso la etiqueta de Rocío no las lleva.

## Unidades: `px`, `%`, `em`, `rem`, `vw`, `vh` y `ch`

Una medida en CSS es un número con su **unidad** (*unit*). Hasta ahora usaste sobre todo `px` y `rem`. Hay más, y elegir bien la unidad es la mitad del diseño adaptable, porque cada una se mide contra algo distinto.

> **Imagínalo así.** Es como dar una distancia. «Doscientos metros» es fijo. «Dos cuadras» depende de cómo sean las cuadras del barrio. «La mitad del camino» depende de adónde vas. Ninguna es mejor: sirven para cosas distintas. Las unidades de CSS son lo mismo, cada una con su punto de referencia.

Las unidades se dividen en dos familias. Las **absolutas** valen siempre lo mismo; en pantalla, la única que se usa es `px`. Las **relativas** se calculan a partir de otra cosa:

- **`px`**: un píxel de CSS. Fijo. Sirve para bordes y detalles finos: `border: 1px solid`.
- **`%`**: un porcentaje de algo del elemento que lo contiene, casi siempre su ancho. `width: 50%` es la mitad del ancho del contenedor.
- **`em`**: el tamaño de letra del propio elemento. Si el elemento tiene letra de 20 px, `1em` son 20 px. Usado en `font-size`, se mide contra la letra del padre, y por eso se acumula: un `1.5em` dentro de otro `1.5em` da 2,25 veces la letra original.
- **`rem`** (*root em*, em de la raíz): el tamaño de letra del elemento `html`, la raíz de la página. No se acumula. Si nadie lo cambia, es el tamaño que eligió la persona en su navegador: 16 px de fábrica.
- **`vw`** y **`vh`** (*viewport width* y *viewport height*): un 1 % del ancho y del alto del viewport. `50vw` es media pantalla de ancho.
- **`ch`**: el ancho del carácter «0» en la letra del elemento. Sirve para medir líneas de texto en caracteres.

*Diagrama: **Cada unidad y contra qué se mide.** En el centro, una caja de texto de la página de Rocío. Alrededor, seis flechas hacia su punto de referencia: `rem` hacia el elemento `html` (la letra que eligió la persona, 16 px de fábrica); `em` hacia la letra del propio elemento o de su padre; `%` hacia el ancho del contenedor; `vw` y `vh` hacia la ventana del navegador; `ch` hacia el ancho del «0» en la letra del texto; `px` sin flecha, en una esquina: «fijo». Debajo, tres ejemplos del CSS de Rocío: `p { max-width: 65ch; }`, `--espacio: 1rem` y `width: min(16rem, 60vw)`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-2))

¿Cuál usar? La regla que sigue la página de Rocío es simple. Los **tamaños de letra y los espacios van en `rem`**, para que crezcan si la persona agranda la letra de su navegador. Los **bordes van en `px`**. El **ancho de los párrafos va en `ch`**: `p { max-width: 65ch; }` deja líneas de unos 65 caracteres, cómodas de leer. Los **porcentajes y `vw`** quedan para lo que debe seguir al espacio disponible.

¿Por qué no todo en `px`? Porque una persona que ve poco puede subir la letra del navegador de 16 a 24 px en la configuración. Un texto en `rem` crece con esa elección. Un texto en `px` la ignora: se queda en 17 px, decida lo que decida la persona.

El alto de la pantalla tiene un detalle propio. En los teléfonos, la barra de direcciones aparece y desaparece al desplazarse, y `100vh` puede quedar más alto que lo visible. Para eso existen `svh`, `lvh` y `dvh` (el alto más chico, el más grande y el que cambia en cada momento). La página de Rocío no usa altos de pantalla, pero los verás en muchas portadas.

> **Laboratorio interactivo: Calculadora de unidades**
>
> Mueve el tamaño de letra del navegador, la letra de una tarjeta y el ancho y el alto de la ventana. La tabla calcula cuántos píxeles vale cada medida y la dibuja como una barra. Prueba subir la letra del navegador a 24 px y mira qué medidas crecen, cuáles se quedan quietas y dónde cae el punto de quiebre de `48rem`.
>
> Cuentas con las reglas de CSS; el ancho de `ch` lo mide tu navegador con la letra de la página de Rocío (`system-ui`). Las barras naranjas son las que cambiaron con tu último movimiento.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-lab-2

## Primero el móvil (*mobile first*)

Ya tienes la etiqueta y las unidades. Falta decidir **en qué orden** se escribe el CSS. Hay dos caminos. El primero es diseñar para la pantalla grande y después quitar y apretar para el teléfono. El segundo es al revés: empezar por el teléfono y agregar cuando sobra espacio. El segundo se llama **primero el móvil** (*mobile first*), y es el que sigue la página de Rocío.

> **Imagínalo así.** Es como armar una maleta de mano antes que una maleta grande. Si empiezas por la de mano, eliges lo esencial: lo que no cabe, no hacía falta. Pasar después a la maleta grande es fácil: agregas. Al revés, empezar por la grande y después intentar meter todo en la de mano es una pelea con cada prenda.

En CSS, primero el móvil quiere decir esto: **el CSS sin condiciones es el del teléfono**. Una columna, todo apilado, de arriba abajo. Esa es la base que reciben todos. Después, para las pantallas anchas, se **agregan** columnas con una condición. Mira la presentación de Rocío:

```
/* Base: para todos. En el teléfono, el retrato arriba y el texto abajo. */
.presentacion {
  display: grid;
  gap: calc(var(--espacio) * 2);
  align-items: center;
}

/* Desde 48rem de ancho, se agrega una columna. */
@media (min-width: 48rem) {
  .presentacion { grid-template-columns: auto 1fr; }
  .dos-columnas { grid-template-columns: 1fr 1fr; }
}
```

Fíjate en lo que no hay. No hay una regla que diga «en el teléfono, una columna»: una cuadrícula sin `grid-template-columns` ya tiene una sola columna. El teléfono recibe el CSS más corto y más simple. La complejidad aparece solo donde hay espacio para ella.

*Diagrama: **Primero el móvil: la base y lo que se agrega.** A la izquierda, el CSS en dos capas. Abajo, la capa «base, para todos»: la presentación sin columnas, las etiquetas con `flex-wrap`, la cuadrícula de proyectos. Arriba, la capa «desde 48rem»: `grid-template-columns: auto 1fr` para la presentación y `1fr 1fr` para Habilidades y Formación. A la derecha, el resultado: un teléfono de 390 px que recibe solo la base (una columna: retrato, texto, experiencia, habilidades, formación) y una pantalla de 1.280 px que recibe la base más la capa de arriba (retrato y texto lado a lado, Habilidades y Formación lado a lado). Una flecha entre las dos dice «se agrega, no se quita».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-3))

Hay una segunda ventaja, menos visible. Los teléfonos suelen tener procesadores más lentos y conexiones peores. Si el teléfono recibe la versión más simple y la pantalla grande la más elaborada, cada uno hace el trabajo que puede.

## Consultas de medios (`@media`) y puntos de quiebre

Una **consulta de medios** (*media query*) es una regla de CSS con una condición: «aplica esto solo si…». Se escribe con `@media`, la condición entre paréntesis y las reglas entre llaves:

```
@media (min-width: 48rem) {
  /* estas reglas valen solo si el viewport mide 48rem o más */
}
```

`min-width: 48rem` se lee «ancho mínimo de 48rem»: la condición se cumple de ese ancho para arriba. Su par es `max-width`, que se cumple de ese ancho para abajo. Con primero el móvil casi siempre se usa `min-width`, porque se agrega hacia arriba. Desde 2023, los navegadores principales también entienden la forma con signos, `@media (width >= 48rem)`, que dice lo mismo.

El ancho donde cambia la maquetación se llama **punto de quiebre** (*breakpoint*). La página de Rocío tiene uno: 48rem. Con la letra de fábrica del navegador son 768 px. Un detalle: dentro de una consulta de medios, `rem` vale la letra que eligió la persona en el navegador, no la que pongas en `html`. Si la persona sube la letra a 24 px, el punto de quiebre se corre a 1.152 px. Es justo lo que conviene: con letra grande, dos columnas dejarían muy pocas palabras por línea, y la página se queda en una columna más tiempo.

¿Cómo se eligen los puntos de quiebre? La tentación es usar los anchos de los teléfonos de moda. Es una mala idea: hay cientos de tamaños y cambian cada año. Lo que funciona es mirar el **contenido**. Se abre la página, se ensancha la ventana poco a poco y se agrega un punto de quiebre donde el diseño empieza a verse mal: líneas demasiado largas, columnas vacías, cajas que se estiran sin sentido. En la página de Rocío, por debajo de unos 768 px el retrato y el texto lado a lado dejan muy pocas palabras por renglón. Por eso el quiebre está ahí.

*Diagrama: **Los puntos de quiebre de la página de Rocío.** Una regla horizontal de 320 a 1.280 px. Sobre la regla, miniaturas de la página en cuatro anchos: 390 px (una columna), 540 px (una columna, y en Proyectos la tarjeta con la imagen al lado del texto), 768 px (retrato y texto lado a lado) y 1.280 px (el contenido detenido en 960 px, centrado). Debajo, marcas en cada ancho donde algo cambia: 320 px, el título llega a su mínimo de 32 px; 427 px, el retrato llega a 16rem; 568 px, los proyectos pasan a dos columnas; 768 px (48rem), la única consulta de medios; 848 px, tres columnas de proyectos; 987 px, el título llega a su máximo; 992 px, el contenido deja de crecer. Al pie: «una sola consulta de medios; lo demás cambia solo, con `clamp`, `min` y `auto-fit`».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-4))

Las consultas de medios preguntan por más cosas que el ancho. Algunas que ya conoces o que vas a usar:

- `(prefers-color-scheme: dark)`: la persona eligió el tema oscuro en su sistema. Rocío lo usa desde el capítulo 5.
- `(prefers-reduced-motion: reduce)`: la persona pidió menos movimiento, porque las animaciones la marean o la distraen. La página de Rocío apaga transiciones y animaciones.
- `print`: la página se está imprimiendo. Rocío esconde el menú y el botón, y pone el texto negro sobre blanco.

```
@media (prefers-reduced-motion: reduce) {
  * { scroll-behavior: auto !important; transition: none !important; animation: none !important; }
}

@media print {
  .cabecera nav, .boton { display: none; }
  body { background: #fff; color: #000; }
  a { color: #000; }
}
```

> **Laboratorio interactivo: La página a distintos anchos**
>
> La página de Rocío dentro de un marco cuyo ancho controlas, con su HTML y su CSS reales (las fotos van como recuadros de color). Arrastra el ancho de 320 a 1.280 px y lee lo que mide el navegador: qué consulta de medios está activa, cuántas columnas tiene la presentación, cuánto mide el título y si aparece desborde horizontal. Cambia a «Columnas fijas» para ver la versión sin `@media` romperse, y quita la etiqueta `viewport` para ver cómo la dibujaría un teléfono.
>
> El HTML y el CSS son los de `cap07_diseno_adaptable/`; las fotos se reemplazan por recuadros de color. Las cifras de abajo las mide tu navegador dentro del marco.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-lab-1

### Práctica (en el navegador): La página personal en el modo de dispositivo

Vas a mirar la página en varios tamaños de teléfono sin tener los teléfonos. Necesitas Chrome o Edge y las carpetas `cap06_flexbox_y_grid/` y `cap07_diseno_adaptable/` del proyecto ([descárgalo aquí](https://aaramirez.github.io/paginas-web/pagina-personal.zip) si todavía no lo tienes).

1. Abre `cap06_flexbox_y_grid/index.html` con doble clic. Abre las herramientas del desarrollador con F12 (en macOS, Cmd+Opción+I) y activa el **modo de dispositivo** (*Device toolbar*) con el botón del teléfono y la tableta, arriba a la izquierda, o con Ctrl+Mayús+M (en macOS, Cmd+Mayús+M).
2. En la lista de dispositivos, arriba, elige un teléfono (por ejemplo, un iPhone). Mira el tamaño de la letra y del retrato. Después elige «Dimensions: Responsive» y arrastra el borde derecho de la página hacia la izquierda, despacio, mirando el ancho en el campo de arriba.
3. Haz lo mismo con `cap07_diseno_adaptable/index.html`, hasta 320 px.
4. En el menú de tres puntos del modo de dispositivo, elige «Mostrar consultas de medios» (*Show media queries*). Aparece una barra de colores sobre la página: haz clic en el tramo de `min-width: 48rem` y mira cómo salta el ancho.
5. Elige dos teléfonos de la lista (por ejemplo, un iPhone y un Pixel) y compara.

**Qué observar:** la versión del capítulo 6 no tiene la etiqueta `viewport`, así que el teléfono simulado la dibuja como si midiera 980 px y después la encoge entera para que quepa: la letra queda diminuta y hay que hacer zoom para leer. No se rompe, pero no se puede leer. La del capítulo 7 llega a 320 px sin desplazamiento horizontal: a ese ancho el título mide 32 px, el mínimo de su `clamp`. La barra de consultas de medios muestra una sola consulta, la de 48rem, y la presentación pasa de una a dos columnas justo al cruzarla. El modo de dispositivo cambia el tamaño y simula el tacto, pero no el procesador ni la red del teléfono: es una aproximación.

### Práctica (en el navegador): La regla `@media` que se activa en cada ancho

Vas a ver en el panel Estilos cómo aparece y desaparece la regla de la consulta de medios. Usa `cap07_diseno_adaptable/index.html` con el modo de dispositivo de la práctica anterior.

1. En el panel **Elementos** (*Elements*), elige con el selector (la flecha de arriba a la izquierda) la presentación: el bloque con el retrato y el nombre. En el HTML queda marcado `<section class="presentacion">`.
2. Pon el ancho en 700 px. Mira el panel **Estilos** (*Styles*), a la derecha o abajo: busca las reglas de `.presentacion`.
3. Cambia el ancho a 800 px y vuelve a mirar.
4. Al lado de `<section class="presentacion">` hay una insignia `grid`. Actívala para ver las columnas dibujadas sobre la página en los dos anchos.

**Qué observar:** a 700 px, el panel Estilos muestra una sola regla `.presentacion`, con `display: grid`. A 800 px aparece otra encima, con el rótulo `@media (min-width: 48rem)` y `grid-template-columns: auto 1fr`. El panel solo lista las reglas que se cumplen. La superposición de la cuadrícula muestra una columna a 700 px y dos a 800 px.

### Práctica (en el navegador): Una pantalla de impresión y menos movimiento

Vas a emular dos preferencias desde la pestaña Renderizado, sin imprimir nada ni cambiar la configuración de tu sistema. Usa `cap07_diseno_adaptable/index.html`, ahora sin el modo de dispositivo.

1. En las herramientas del desarrollador, abre el menú de tres puntos y elige «Más herramientas» y después **Renderizado** (*Rendering*). Se abre una pestaña abajo.
2. Busca «Emular el tipo de medio CSS» (*Emulate CSS media type*) y elige `print`.
3. Vuelve a poner «Sin emulación». Busca ahora la preferencia `prefers-reduced-motion` (*Emulate CSS media feature prefers-reduced-motion*) y elige `reduce`.
4. Con esa emulación activa, elige cualquier elemento en Elementos y busca en Estilos la regla `@media (prefers-reduced-motion: reduce)`.

**Qué observar:** con `print`, el menú y el botón «Escríbeme para un encargo» desaparecen, el fondo queda blanco y los enlaces negros: es lo que saldría en papel. Con `reduce`, a la vista no cambia nada, porque la página de Rocío no tiene animaciones. Lo que cambia es que la regla con `transition: none` y `animation: none` aparece activa en Estilos: si mañana Rocío agrega una animación, quien pidió menos movimiento no la verá. Las emulaciones se apagan al cerrar las herramientas.

## Tamaños fluidos con `clamp`, `min` y `max`

Las consultas de medios cambian el diseño a saltos: de una columna a dos en 768 px. Para muchas medidas no hace falta un salto. Conviene que crezcan poco a poco con la pantalla, pero sin pasarse. Para eso hay tres funciones de CSS que hacen cuentas.

> **Imagínalo así.** Piensa en el termostato de un aire acondicionado con un mínimo y un máximo. Dentro del rango, la temperatura sigue a lo que pidas. Pero nunca baja de 18 grados ni sube de 26, por mucho que muevas la perilla. `clamp` es ese termostato para las medidas.

- **`min(a, b)`** usa el más chico de los dos valores.
- **`max(a, b)`** usa el más grande.
- **`clamp(mínimo, preferido, máximo)`** usa el preferido, pero nunca menos que el mínimo ni más que el máximo.

El título de Rocío usa `clamp`:

```
h1 { font-size: clamp(2rem, 1.4rem + 3vw, 3.25rem); }
```

El valor preferido, `1.4rem + 3vw`, mezcla una parte fija y una parte que sigue la pantalla. Haz la cuenta con la letra de fábrica (1rem = 16 px). En un teléfono de 390 px: 22,4 + 11,7 = 34,1 px. En una pantalla de 1.280 px daría 60,8 px, pero el máximo lo frena en 3.25rem, 52 px. Y el mínimo, 2rem (32 px), se alcanza en 320 px de ancho: más angosto que eso, el título no se achica más.

*Diagrama: **El título de Rocío con `clamp`.** Una gráfica: en el eje horizontal, el ancho de la pantalla de 320 a 1.280 px; en el vertical, el tamaño del título en píxeles. Una línea gris punteada muestra el valor preferido, `1.4rem + 3vw`, que sube sin parar. La línea de color, el resultado de `clamp`, es plana en 32 px hasta 320 px, sube en diagonal entre 320 y 987 px y vuelve a ser plana en 52 px desde ahí. Marcas: 390 px → 34,1 px; 768 px → 45,4 px; 1.280 px → 52 px. A la derecha, la misma idea para `h2`: `clamp(1.4rem, 1.1rem + 1.2vw, 1.9rem)`, de 22,4 a 30,4 px.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-5))

¿Por qué no usar solo `5vw`? Porque un tamaño hecho solo con `vw` no responde al zoom: si la persona hace zoom en la computadora, la ventana medida en píxeles de CSS se achica y el texto en `vw` se achica con ella. La parte en `rem` del valor preferido asegura que el texto siempre crezca con el zoom y con la letra del navegador.

`min` aparece dos veces en la página de Rocío. El ancho del contenido:

```
.cabecera, main, .pie {
  width: min(100% - 2 * var(--espacio), var(--ancho-maximo));
  margin-inline: auto;
}
```

En un teléfono de 390 px, el primer valor es 358 px (todo el ancho menos 1rem de cada lado) y gana, porque es el más chico. En una pantalla de 1.280 px, el segundo, 60rem (960 px), es el más chico y gana. Una sola línea reemplaza a una consulta de medios. La segunda vez es el retrato, `width: min(16rem, 60vw)`: en un teléfono de 390 px mide 234 px; desde unos 427 px de ancho llega a 16rem y se queda ahí.

## Consultas de contenedor (`@container`)

Una consulta de medios pregunta por la ventana. Pero muchas veces lo que importa no es cuánto mide la ventana, sino cuánto espacio tiene **la caja** donde está el componente. Las tarjetas de proyectos de Rocío son el ejemplo: la misma tarjeta puede estar sola en una fila ancha o apretada en una cuadrícula de tres.

> **Imagínalo así.** Un mueble no pregunta cuánto mide la casa: pregunta cuánto mide la pared donde lo vas a poner. Una cómoda que en la sala cabe de frente, en el pasillo va de lado, aunque la casa sea la misma. Las tarjetas también deberían mirar su pared, no la casa.

Una **consulta de contenedor** (*container query*) hace eso: aplica reglas según el ancho de un elemento contenedor, no de la ventana. Son dos pasos. Primero, se declara qué elemento es el contenedor, con `container-type`. Después, se escribe la consulta con `@container`:

```
/* Cada tarjeta se acomoda según su propio ancho, no el de la pantalla. */
.tarjeta {
  container-type: inline-size;
  /* … */
}

@container (min-width: 30rem) {
  .tarjeta article { display: grid; grid-template-columns: 1fr 1fr; align-items: center; }
}
```

`container-type: inline-size` dice: «esta tarjeta es un contenedor, y se puede preguntar por su ancho». La consulta dice: si la tarjeta mide 30rem (480 px) o más, la imagen y el texto se ponen lado a lado; si mide menos, la imagen va arriba y el texto abajo.

Ahora mira lo curioso, medido en el navegador con la página real. A 540 px de ancho de ventana, la cuadrícula de proyectos tiene una sola columna, la tarjeta mide unos 500 px y la imagen se pone al lado del texto. A 600 px caben dos columnas, cada tarjeta mide unos 270 px y la imagen vuelve arriba. **Una ventana más ancha da tarjetas más angostas.** Ninguna consulta de medios podría expresar eso, porque la tarjeta no depende de la ventana, sino del lugar que le tocó.

*Diagrama: **Consulta de medios o consulta de contenedor.** Dos ventanas de la página Proyectos. Izquierda, 540 px: una columna; la tarjeta «Cuentos del río» mide unos 500 px, cruza el umbral de 30rem (480 px, una línea de color sobre la tarjeta) y pone la imagen al lado del texto. Derecha, 600 px: dos columnas; cada tarjeta mide unos 270 px, no llega al umbral y apila la imagen arriba. Abajo, dos preguntas: `@media` «¿cuánto mide la ventana?» y `@container` «¿cuánto mide mi caja?». Al pie: «la ventana creció; la tarjeta se achicó».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html#07-diagrama-6))

Las consultas de contenedor de tamaño funcionan en Chrome, Edge y Safari desde 2022, y en Firefox desde febrero de 2023. Se combinan bien con la cuadrícula `auto-fit` del capítulo 6: la cuadrícula decide cuántas columnas caben y cada tarjeta decide cómo acomodarse en su columna. Ninguna de las dos necesita saber cuánto mide la pantalla.

> **En la práctica.** Los sistemas de componentes grandes empiezan por el móvil y definen pocos puntos de quiebre con nombre. Bootstrap, uno de los más usados, define cinco a partir de 576, 768, 992, 1.200 y 1.400 px, todos con `min-width`. Las tarjetas, los menús y las fichas de producto pasan cada vez más a consultas de contenedor, porque el mismo componente aparece en una columna lateral angosta y en el centro de la página. Para probar, los equipos usan el modo de dispositivo de las herramientas del navegador mientras escriben, y antes de publicar revisan en dos o tres teléfonos reales, porque la emulación no muestra el tacto ni la barra de direcciones que aparece y desaparece. Cómo se organizan los estilos de una aplicación entera, con tokens de diseño, está en [Frontend](https://aaramirez.github.io/frontend/08-estilos.html).

## Lo que te llevas

**Diseñar para el teléfono primero y agregar espacio después.** La etiqueta `viewport` le dice al teléfono que no finja una pantalla de 980 px, y sin ella nada de lo demás funciona. Las letras y los espacios van en `rem`, para respetar la letra que eligió la persona; los bordes en `px`; las líneas de texto en `ch`. El CSS sin condiciones es el del teléfono, una columna, y las consultas de medios con `min-width` agregan columnas donde el contenido lo pide: en la página de Rocío, una sola, en 48rem. Lo que puede crecer poco a poco crece con `clamp`, `min` y `max`, sin saltos. Y lo que depende de su caja y no de la pantalla, como las tarjetas de proyectos, se acomoda con una consulta de contenedor. En el capítulo siguiente, la misma página para quien no ve bien, no usa ratón o escucha la página con un lector de pantalla.

## Pruébate

### Pruébate

- **¿Qué hace el navegador de un teléfono con una página que no tiene la etiqueta `viewport`?**
  Respuesta: La maqueta como si la pantalla midiera unos 980 px y después la encoge para que quepa. La letra se ve diminuta y las consultas de medios pensadas para el teléfono no se activan.
- **Un párrafo tiene `font-size: 1.5em` y está dentro de una caja con `font-size: 1.5em`, en una página con la letra de fábrica. ¿Cuánto mide su letra? ¿Y si fueran `1.5rem`?**
  Respuesta: Con `em` se acumula: 16 × 1,5 × 1,5 = 36 px. Con `rem` no se acumula: 16 × 1,5 = 24 px, porque `rem` siempre mira la letra del elemento `html`.
- **¿Por qué la página de Rocío no tiene una regla que diga «en el teléfono, una columna»?**
  Respuesta: Porque sigue primero el móvil: el CSS sin condiciones ya es el del teléfono, y una cuadrícula sin `grid-template-columns` tiene una sola columna. La consulta de medios de 48rem solo agrega columnas.
- **¿Cuánto mide el título de Rocío, `clamp(2rem, 1.4rem + 3vw, 3.25rem)`, en una pantalla de 1.280 px, y por qué?**
  Respuesta: 52 px. El valor preferido daría 22,4 + 38,4 = 60,8 px, pero el máximo, 3.25rem, lo frena en 52 px.
- **A 540 px de ventana, la tarjeta de proyecto pone la imagen al lado del texto, y a 600 px la pone arriba. ¿Por qué una ventana más ancha da una tarjeta más angosta?**
  Respuesta: Porque a 600 px la cuadrícula `auto-fit` ya tiene espacio para dos columnas, y cada tarjeta queda de unos 270 px, por debajo del umbral de 30rem de su consulta de contenedor. La tarjeta mira su propio ancho, no el de la ventana.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la relación de píxeles del dispositivo (*device pixel ratio*) y cuánto vale en tu teléfono?
   Pista: busca «window.devicePixelRatio» y prueba la Consola en tu propio teléfono o en el modo de dispositivo.
2. ¿Por qué el viewport fingido de los primeros teléfonos medía justo unos 980 píxeles?
   Pista: busca la historia de la etiqueta viewport en el Safari del primer iPhone, de 2007.
3. ¿Qué preguntan las consultas de medios `(hover: hover)` y `(pointer: coarse)`, y para qué servirían en una página que se usa con el dedo y con el ratón?
   Pista: busca «media query pointer coarse hover».
4. ¿Qué son las unidades de contenedor como `cqi` y para qué servirían en las tarjetas de Rocío?
   Pista: busca «container query length units».
5. ¿Qué pasa con el diseño cuando la persona pone su teléfono de lado? ¿Hay consultas de medios para la orientación?
   Pista: busca «media query orientation landscape».

## Para saber más

### Para saber más

- [Diseño web adaptable](https://developer.mozilla.org/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) · la guía de MDN, con la historia, la etiqueta viewport y las consultas de medios
- [clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) · la referencia de MDN, con ejemplos de letra fluida, en inglés
- [Container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries) · cómo declarar un contenedor y escribir sus consultas, en inglés
- [Simular dispositivos móviles con el modo de dispositivo](https://developer.chrome.com/docs/devtools/device-mode) · la documentación de las herramientas de Chrome que usaste en las prácticas, en inglés
- [Container queries land in stable browsers](https://web.dev/blog/cq-stable) · el anuncio de web.dev con las versiones de cada navegador, en inglés

---

# Accesibilidad del marcado

*Tu página personal ya se ve bien en un teléfono y en una pantalla grande. Ahora piensa en quien la visita sin ver bien, sin ver nada, sin ratón o con el sol pegando en la pantalla. Este capítulo recorre la página de Rocío con esos ojos: las pautas WCAG en lenguaje sencillo, el gris que no se lee y cómo medir su contraste, los textos alternativos que dicen lo que importa, el foco que siempre se ve y un enlace para saltar el menú, enlaces que dicen adónde llevan y los tres atributos de ARIA que la página necesita, ni uno más. Al final, Lighthouse le pone 100 a la página, y descubres lo que esa nota no mira.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html.

## Quiénes usan la web de otra manera: ver poco, no ver, no usar ratón, no oír

Rocío quiere que su página la vea cualquier posible cliente. Entre ellos hay una editora que usa lentes y agranda la letra del navegador, un dueño de café que tiene la muñeca enyesada y navega con el teclado, y un periodista ciego que escucha las páginas con un programa que las lee en voz alta. Los tres tienen que poder leer su experiencia, ver sus proyectos y escribirle.

> **Imagínalo así.** Piensa en la rampa de la entrada de un edificio. Se construyó para las sillas de ruedas, pero la usan también el repartidor con su carrito, la mamá con el coche del bebé y el viajero con su maleta. Nadie la siente como un estorbo. La accesibilidad en una página funciona igual: lo que se hace para quien más lo necesita termina sirviéndole a todo el mundo.

La **accesibilidad** (*accessibility*, abreviada a11y: la a, once letras y la y) es que una página se pueda usar con cualquier combinación de capacidades. Según la Organización Mundial de la Salud, unas 1.300 millones de personas viven con una discapacidad importante: una de cada seis. Y a esas se suman las situaciones de un rato: un brazo enyesado, una pantalla al sol, un bebé dormido en un brazo, un lugar donde no se puede poner sonido.

Las formas de usar la web son muchas. Estas son las que más tocan a una página como la de Rocío:

- **Ver poco.** Se agranda la página con el zoom del navegador, se sube el tamaño de letra o se usa un **magnificador** (*screen magnifier*), un programa que muestra una parte de la pantalla muy ampliada. Lo que más molesta: texto con poco contraste y páginas que se rompen al agrandar.
- **Ver los colores de otra manera.** Más o menos uno de cada doce hombres, y muchas menos mujeres, confunde el rojo y el verde. Si la única diferencia entre dos cosas es el color, para esa persona no hay diferencia.
- **No ver.** Se usa un **lector de pantalla** (*screen reader*), un programa que lee en voz alta, o en una línea braille, lo que hay en la página: Narrador en Windows, VoiceOver en macOS y en el iPhone, TalkBack en Android, y NVDA, gratuito, o JAWS, de pago, en Windows. La persona no recorre la página con la vista: salta de título en título, de enlace en enlace, de región en región.
- **No usar el ratón.** Por temblor, por una lesión, por costumbre o porque se maneja la computadora con un solo interruptor o con la voz. Todo tiene que poder hacerse con el teclado.
- **No oír.** Un video necesita subtítulos y un audio, su transcripción. La página de Rocío no tiene ni audio ni video, así que este caso casi no la toca.

*Diagrama: **Quién visita la página de Rocío y con qué.** Cinco tarjetas en fila, cada una con una persona, la herramienta que usa y lo que necesita de la página. Ver poco: zoom y letra grande; necesita contraste y que nada se rompa al agrandar. Ver los colores de otra manera: necesita que el color no sea la única pista. No ver: lector de pantalla; necesita títulos en orden, regiones con nombre y textos alternativos. Sin ratón: teclado; necesita foco visible, un orden lógico y un atajo para saltar el menú. No oír: subtítulos y transcripciones (la página de Rocío no tiene audio). Abajo, una franja: «y las situaciones de un rato: un brazo enyesado, la pantalla al sol».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-1))

Casi todo lo que necesitan esas personas ya lo empezaste en el [capítulo 3](https://aaramirez.github.io/paginas-web/03-html-semantico.html): encabezados en orden, regiones (`header`, `nav`, `main`, `footer`), `lang="es"` en el `html`. Este capítulo agrega lo que falta. Todo está en la carpeta `cap08_accesibilidad_del_marcado/`, y la diferencia con la del capítulo 7 cabe en una pantalla.

## Las pautas WCAG en lenguaje sencillo

¿Cómo se sabe si una página es accesible? Hay una norma internacional para eso. Se llama **WCAG** (*Web Content Accessibility Guidelines*, Pautas de Accesibilidad para el Contenido Web) y la publica el **W3C** (*World Wide Web Consortium*), el organismo que escribe los estándares de la web. La versión vigente, la 2.2, es Recomendación del W3C desde el 5 de octubre de 2023 (con una edición corregida en diciembre de 2024). Es la que piden muchas leyes y contratos de accesibilidad en el mundo.

> **Imagínalo así.** Piensa en un reglamento de construcción. No dice cómo tiene que verse una casa: dice que las escaleras necesitan pasamanos, que las puertas deben medir un mínimo y que tiene que haber salida de emergencia. WCAG es lo mismo para las páginas: no dicta el diseño, dice qué tiene que cumplir para que todos puedan entrar.

WCAG se organiza en cuatro **principios**, que se recuerdan por sus iniciales en inglés, POUR. Una página tiene que ser:

- **Perceptible** (*Perceivable*): todo lo que hay se puede percibir con algún sentido. Una imagen tiene un texto que la reemplaza; el texto se distingue del fondo.
- **Operable** (*Operable*): todo se puede usar, con ratón, con teclado o con lo que sea. El foco se ve y sigue un orden.
- **Comprensible** (*Understandable*): el texto se entiende y la página se comporta como se espera. El idioma está declarado.
- **Robusta** (*Robust*): el marcado es correcto, y los navegadores y las tecnologías de apoyo lo interpretan bien.

Debajo de los cuatro principios hay 13 pautas y, debajo de ellas, 86 **criterios de conformidad** (*success criteria*): reglas concretas que se pueden comprobar. Cada criterio tiene un número, un nombre y un nivel. Hay tres niveles: **A** (lo mínimo), **AA** (lo que se pide casi siempre) y **AAA** (lo más exigente, que no se exige para un sitio entero). Una página «cumple AA» cuando cumple todos los criterios A y AA.

Los criterios que usa este capítulo son pocos, y conviene tenerlos a mano:

| Criterio | Nivel | En pocas palabras |
|---|---|---|
| 1.1.1 Contenido no textual | A | Cada imagen con información tiene un texto alternativo |
| 1.4.1 Uso del color | A | El color no es la única forma de dar una información |
| 1.4.3 Contraste (mínimo) | AA | Texto con contraste de 4,5:1, o 3:1 si es grande |
| 1.4.11 Contraste no textual | AA | Bordes de controles y el contorno del foco, 3:1 |
| 2.1.1 Teclado | A | Todo se puede hacer con el teclado |
| 2.4.1 Evitar bloques | A | Hay una forma de saltar lo que se repite en cada página |
| 2.4.3 Orden del foco | A | El foco recorre la página en un orden con sentido |
| 2.4.4 Propósito de los enlaces | A | Se entiende adónde lleva cada enlace |
| 2.4.7 Foco visible | AA | Siempre se ve dónde está el foco |
| 2.5.8 Tamaño del objetivo (mínimo) | AA | Lo que se toca mide al menos 24 × 24 píxeles de CSS |

*Diagrama: **WCAG 2.2: cuatro principios, con la página de Rocío.** Cuatro columnas, una por principio. Perceptible: el retrato con su texto alternativo y el gris del texto suave con su contraste. Operable: el foco con su contorno, el enlace «Saltar al contenido» y los enlaces del menú de 44 px de alto. Comprensible: `lang="es"` y el menú igual en las tres páginas. Robusta: el marcado semántico y los atributos de ARIA bien puestos. Debajo de cada columna, los criterios que tocan. Abajo, una escalera de tres peldaños: A, AA y AAA, con AA marcado como «lo que se pide casi siempre».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-2))

Para empezar no hace falta leer las pautas enteras: el W3C publica un resumen, *WCAG 2 at a Glance*, y una página que explica cada criterio con ejemplos (están en «Para saber más»).

## Contraste de color

El **contraste** (*contrast*) es cuánto se distingue un color de otro. WCAG lo mide con una **relación de contraste** (*contrast ratio*) que va de 1:1 (el mismo color, no se distingue nada) a 21:1 (negro sobre blanco). La cuenta compara la **luminancia relativa** (*relative luminance*), lo claro que se ve cada color al ojo humano, que pesa mucho más el verde que el azul.

> **Imagínalo así.** Es como leer un cartel pintado en la pared. Letras negras sobre pared blanca se leen desde lejos. Letras gris claro sobre pared crema se leen si estás cerca, con buena luz y buena vista. Con anteojos sucios, al atardecer o desde el otro lado de la calle, desaparecen.

Los umbrales del criterio 1.4.3 son dos: **4,5:1** para el texto normal y **3:1** para el texto grande, que WCAG define como 18 puntos o más (unos 24 px), o 14 puntos en negrita (unos 18,7 px). El nivel AAA pide 7:1 y 4,5:1. Y el criterio 1.4.11 pide 3:1 para lo que no es texto pero hay que ver: el borde de un campo de formulario o el contorno del foco.

Ahora mira la página de Rocío como quedó en el capítulo 7. El texto suave (el oficio bajo el nombre, las fechas, los títulos de la formación, el pie de foto y el pie de página) usa `--color-suave: #9a8d85` sobre el fondo `#fffaf5`. La cuenta da **3,10:1**. No llega a 4,5:1. Para quien ve bien, en una buena pantalla y en una habitación oscura, se lee. Para la editora de los lentes, al mediodía, no.

La corrección del capítulo 8 es una sola línea, porque los colores son variables desde el [capítulo 5](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html):

```
--color-suave: #6b5f58;
```

El nuevo gris da **5,95:1** sobre el fondo. El resto de la paleta ya cumplía: el texto principal, `#2b2522`, da 14,56:1; el color de acento de los enlaces, `#b4472f`, da 5,21:1; el texto blanco del botón sobre ese acento, 5,41:1. Y el tema oscuro también: el gris suave del modo oscuro, `#c3b5aa` sobre `#1d1a18`, da 8,66:1.

*Diagrama: **Los colores de Rocío en la escala de contraste.** Una regla horizontal de 1:1 a 21:1, con dos líneas verticales: 3:1 («texto grande, bordes y foco») y 4,5:1 («texto normal, AA»), y una tercera en 7:1 («AAA»). Sobre la regla, muestras de texto con su relación, todas sobre el fondo `#fffaf5`: el gris del capítulo 7, `#9a8d85`, en 3,10:1, del lado que no cumple, marcado en naranja; el gris corregido del capítulo 8, `#6b5f58`, en 5,95:1; el acento `#b4472f` en 5,21:1; el texto `#2b2522` en 14,56:1. Abajo, el botón: blanco sobre el acento, 5,41:1.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-3))

No hace falta hacer la cuenta a mano: el selector de color del panel Estilos la muestra (lo usaste en el capítulo 5), y también la calculadora en línea de WebAIM y el laboratorio de este capítulo.

Hay una regla que va con el contraste: el criterio 1.4.1 dice que **el color no puede ser la única pista**. En la página de Rocío, los enlaces dentro del texto llevan subrayado además del color de acento, y la página actual del menú se marca con un recuadro relleno, no solo con otro color de letra. Quien no distingue el color igual nota la diferencia.

> **Laboratorio interactivo: Auditor de contraste en vivo**
>
> Elige el color del texto y del fondo, o toca uno de los pares de la página de Rocío. El auditor calcula la relación de contraste con la fórmula de WCAG 2.2, dice qué niveles cumple para texto normal, texto grande y elementos que no son texto, y muestra cómo se vería un trozo de la página con esos colores. Si no cumple, propone el color más parecido que sí llega a 4,5:1.
>
> La relación se calcula con la fórmula de WCAG 2.2: luminancia relativa de cada color y (L1 + 0,05) / (L2 + 0,05). La muestra usa las letras de la página de Rocío.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-lab-1

### Práctica (en el navegador): La página vista con otros ojos

Vas a emular cinco formas de ver con la pestaña Renderizado de las herramientas de Chrome o Edge, sin instalar nada. Usa `cap07_diseno_adaptable/index.html` y `cap08_accesibilidad_del_marcado/index.html`, abiertas con doble clic en dos pestañas.

1. En la pestaña de la página del capítulo 7, abre las herramientas del desarrollador (F12; en macOS, Cmd+Opción+I). En el menú de tres puntos, elige «Más herramientas» y después **Renderizado** (*Rendering*).
2. Busca la opción para emular deficiencias de visión (*Emulate vision deficiencies*). Prueba una por una: visión borrosa (*Blurred vision*), contraste reducido (*Reduced contrast*), protanopia, deuteranopia, tritanopia y acromatopsia (sin colores).
3. En cada una, intenta leer las fechas de la experiencia y el oficio bajo el nombre.
4. Repite con la página del capítulo 8.
5. Con acromatopsia, en las dos, busca cómo distingues en el menú la página donde estás y los enlaces dentro del texto.

**Qué observar:** con visión borrosa y con contraste reducido, las fechas en `#9a8d85` del capítulo 7 se vuelven casi invisibles; en `#6b5f58` se siguen leyendo. Con acromatopsia, en el capítulo 8 la página actual del menú se reconoce por su recuadro relleno, y los enlaces del texto por su subrayado: no dependen del color. En el capítulo 7, el menú no marca la página actual de ninguna forma. La emulación es una aproximación: sirve para descubrir problemas, no para saber cómo ve cada persona.

## Textos alternativos: cuándo describir una imagen y cuándo no

Un **texto alternativo** (*alternative text*) es el que reemplaza a una imagen cuando no se puede ver: lo lee el lector de pantalla, aparece si la imagen no carga y lo usan los buscadores para saber qué hay en ella. Se escribe en el atributo `alt` de `img`. Lo exige el criterio 1.1.1.

> **Imagínalo así.** Imagina que le describes una foto a una amiga por teléfono. No le dices «es una foto». Tampoco le cuentas cada píxel. Le dices lo que importa para la conversación: si hablan de la boda, quién está en la foto; si hablan del vestido, cómo es el vestido. El `alt` es esa frase, y depende de para qué está la imagen en la página.

El W3C propone un árbol de decisión, y en la práctica se resume en cuatro casos:

1. **La imagen da información.** El `alt` describe lo que importa en ese contexto, en una o dos frases. No empieza con «imagen de» ni «foto de»: el lector de pantalla ya avisa que es una imagen.
2. **La imagen es decorativa.** Un adorno, una textura, un ícono junto a un texto que ya dice lo mismo. Lleva `alt=""`, vacío. Así el lector de pantalla la salta. Sin el atributo, en cambio, muchos lectores leen el nombre del archivo.
3. **La imagen es un enlace o un botón.** El `alt` dice adónde lleva o qué hace, no cómo se ve: un logo que lleva al inicio se llama «Inicio» o con el nombre del sitio.
4. **La imagen tiene texto.** El `alt` repite ese texto.

*Diagrama: **¿Qué `alt` lleva esta imagen?** Un árbol de decisión con cuatro preguntas en rombos, de arriba abajo. ① ¿La imagen tiene texto? Sí: el `alt` repite el texto. ② ¿Es un enlace o un botón? Sí: el `alt` dice adónde lleva o qué hace. ③ ¿Da información que el texto de al lado no da? Sí: el `alt` describe lo que importa en este contexto. ④ No, es adorno o repite lo que ya dice el texto: `alt=""`, vacío. A la derecha, dos ejemplos de la página de Rocío: el retrato, que llega al caso ③, y una cinta decorativa hipotética, que llega al ④. Abajo, en naranja, lo que no se hace: `alt="imagen"`, `alt="rocio-400.jpg"`, o un `alt` que repite el título que está justo al lado.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-4))

La página de Rocío tiene cuatro imágenes con información: su retrato y las tres portadas de proyectos. En el capítulo 7 sus `alt` eran así:

```
<img class="retrato" src="img/rocio-400.jpg" … alt="Retrato de Rocío Andrade">
<img src="img/cuentos-del-rio-600.webp" … alt="Portada de «Cuentos del río»">
```

Tienen texto, así que ninguna herramienta los marca como error. Pero dicen poco. «Retrato de Rocío Andrade» no cuenta que es una ilustración ni cómo es, y el estilo de una ilustradora es justo lo que el visitante quiere conocer. «Portada de «Cuentos del río»» casi repite el título que viene justo después, en el `h2` de la tarjeta: el lector de pantalla dice «Portada de Cuentos del río, imagen» y en seguida «Cuentos del río, encabezado de nivel 2». La persona oye dos veces el nombre y nunca se entera de cómo es el trabajo.

En el capítulo 8 dicen lo que importa:

```
<img class="retrato" … alt="Retrato ilustrado de Rocío: pelo corto oscuro, blusa azul y un sol amarillo detrás">
<img … alt="Portada de «Cuentos del río»: formas azules y verdes que sugieren agua y piedras">
<img … alt="Cartel del mercado de flores: triángulos y círculos naranjas y fucsias">
<img … alt="Identidad del café de la esquina: bloques marrones y crema">
```

En un portafolio importa cómo se ve el trabajo: colores, formas, estilo. Si las portadas fueran solo un adorno junto a una descripción completa, `alt=""` sería lo correcto.

### Práctica (en la terminal): Lighthouse: lo que encuentra y lo que no

Vas a auditar la página del capítulo 7 con Lighthouse, corregir lo que encuentra y comprobar algo que no encuentra. Lighthouse audita mejor una página servida por un servidor que un archivo abierto con doble clic, así que primero levanta un servidor local en la carpeta del proyecto. Necesitas Python (la alternativa sin Python es la extensión Live Server de Visual Studio Code).

```
# Windows
cd pagina-personal
py -m http.server 8000

# macOS y Linux
cd pagina-personal
python3 -m http.server 8000
```

1. Abre `http://localhost:8000/cap07_diseno_adaptable/` en Chrome. En las herramientas del desarrollador, abre el panel **Lighthouse**. Deja marcada solo la categoría «Accesibilidad» y pulsa «Analizar la carga de la página» (*Analyze page load*).
2. Anota la nota y abre el hallazgo en rojo. Mira qué elementos lista.
3. En tu editor, abre `cap07_diseno_adaptable/css/estilos.css` y cambia `--color-suave: #9a8d85;` por `--color-suave: #6b5f58;`. Guarda, recarga la página y vuelve a analizar.
4. Busca en el informe la auditoría de imágenes (*Image elements have `[alt]` attributes*) y mira si pasó.
5. Ahora cambia el `alt="Retrato de Rocío Andrade"` del retrato en `index.html` por el del capítulo 8. Vuelve a analizar.
6. Al terminar, deja el servidor con Ctrl+C y devuelve el gris original si quieres conservar la carpeta como estaba.

**Qué observar:** en esta máquina, con Lighthouse 13.7, la página del capítulo 7 sacó 94 y un solo hallazgo: el contraste, con 11 elementos que usan `#9a8d85` (el oficio, las fechas, la formación, el pie de foto y el pie de página). Con `#6b5f58`, la nota sube a 100. La auditoría de imágenes pasa **con** `alt="Retrato de Rocío Andrade"` y pasa igual con el `alt` bueno: Lighthouse comprueba que el atributo exista, no que diga algo útil. Por eso el cambio del paso 5 no mueve la nota, aunque es el que más le importa a quien no ve. Al final del informe, en «Elementos adicionales para revisar manualmente», Lighthouse lista lo que no puede juzgar, como el orden lógico del foco. Tu nota puede variar un poco con otra versión de Lighthouse.

## El foco visible y el orden con el teclado

El **foco** (*focus*) es el elemento que recibe lo que se hace con el teclado. Quien usa el ratón apunta donde quiere. Quien usa el teclado está siempre **donde está el foco**, y avanza con unas pocas teclas: **Tab** pasa al siguiente enlace o control, **Mayúsculas+Tab** vuelve al anterior, **Enter** sigue un enlace o activa un botón y **Espacio** activa botones y casillas.

> **Imagínalo así.** Es como un guía con una linterna en un museo a oscuras. La linterna ilumina una obra a la vez y avanza en un orden. Si el guía apaga la linterna, el grupo no sabe dónde está. Si salta de una sala a otra sin orden, el grupo se pierde. Y si en cada sala tiene que pasar primero por el mismo pasillo largo, el recorrido se vuelve eterno.

Las tres fallas de la analogía son las tres cosas que arregla este capítulo.

**La linterna apagada.** El navegador dibuja un contorno alrededor del elemento con el foco. Muchas páginas lo borran con `*:focus { outline: none; }` porque «se ve feo» al hacer clic, y quien usa el teclado queda a ciegas: falla el criterio 2.4.7. La página de Rocío hace lo contrario. Dibuja un contorno grueso, del color de acento, y lo hace con `:focus-visible`, una pseudoclase que el navegador aplica cuando el foco llegó por teclado y no con un clic de ratón:

```
/* El foco siempre visible al navegar con el teclado. */
:focus-visible {
  outline: 3px solid var(--color-acento);
  outline-offset: 3px;
}
```

El acento da 5,21:1 sobre el fondo, más que los 3:1 que pide el criterio 1.4.11 para el contorno del foco.

**El pasillo de cada sala.** Cada página de Rocío empieza con el nombre y tres enlaces de menú. Sin un atajo, quien usa el teclado pasa por esos cuatro enlaces en cada página antes de llegar al contenido. El criterio 2.4.1 pide una forma de saltarlos. La más simple es un **enlace para saltar al contenido** (*skip link*): el primer enlace de la página, escondido hasta que recibe el foco, que lleva al `main`:

```
<a class="saltar" href="#contenido">Saltar al contenido</a>
…
<main id="contenido">
```

```
/* El enlace para saltar al contenido aparece solo al recibir el foco. */
.saltar {
  position: absolute;
  left: var(--espacio);
  top: -3rem;
  /* … colores y bordes … */
}
.saltar:focus { top: var(--espacio); }
```

Se esconde corriéndolo hacia arriba, fuera de la pantalla: con `display: none` no podría recibir el foco.

**El orden sin sentido.** El foco recorre los elementos en el orden en que están en el HTML. Por eso el HTML tiene que estar en el orden en que se lee (criterio 2.4.3). Dos cosas lo rompen. Una es `tabindex` con un número positivo, que adelanta un elemento a la fuerza en el recorrido: no lo uses nunca. La otra es un CSS que cambia de lugar las cosas en la pantalla (con `order` en Flexbox, o colocando cajas de Grid fuera de su orden): el foco salta de un lado a otro sin lógica visible. La página de Rocío no hace ninguna de las dos.

*Diagrama: **El recorrido del foco en la página de Rocío.** La página de inicio en miniatura con siete paradas numeradas en el orden del Tab. ① «Saltar al contenido», que aparece arriba a la izquierda al recibir el foco. ② el nombre «Rocío Andrade». ③ ④ ⑤ Inicio, Proyectos y Contacto. ⑥ el botón «Escríbeme para un encargo». ⑦ «Ver todos los proyectos». Una flecha curva sale de ① y salta hasta ⑥: con Enter en el atajo, el siguiente Tab llega directo al contenido. Al costado, el contorno de 3 px del color de acento que marca cada parada. Abajo, dos errores en naranja: «`outline: none`: la linterna apagada» y «`tabindex="1"`: el foco salta a otro lado».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-5))

El tamaño también cuenta. El criterio 2.5.8, nuevo en WCAG 2.2, pide que lo que se toca mida al menos 24 × 24 píxeles de CSS. Los enlaces del menú de Rocío tienen relleno, y con el interlineado miden más de 40 px de alto: se tocan bien con el dedo.

> **Laboratorio interactivo: Recorre la página personal solo con el teclado**
>
> Una versión de la página de Rocío con cuatro errores comunes puestos a propósito: sin enlace para saltar, el contorno del foco borrado, un `tabindex` positivo y un enlace «aquí». Usa los botones Tab, Mayúsculas+Tab y Enter como si fueran las teclas, y llega al primer enlace del contenido. La lectura dice dónde está el foco, qué diría un lector de pantalla y cuántas teclas llevas. Arregla los errores uno por uno y repite el recorrido.
>
> Simulado: los botones hacen de teclas y la página no navega. Lo que diría el lector de pantalla es una aproximación; cada lector lo dice con sus palabras.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-lab-2

### Práctica (en el navegador): El orden del foco con la vista de accesibilidad

Vas a ver el orden del HTML numerado sobre la página y a recorrerla con el teclado de verdad. Usa `cap08_accesibilidad_del_marcado/index.html`, abierta con doble clic.

1. Haz clic en la barra de direcciones y, desde ahí, solo teclado: pulsa Tab una vez. Aparece «Saltar al contenido». Pulsa Enter y después Tab otra vez.
2. Recarga y recorre la página entera con Tab, sin el atajo. Cuenta las pulsaciones hasta «Escríbeme para un encargo».
3. Abre las herramientas del desarrollador y, en **Elementos** (*Elements*), elige el `body`. Busca la pestaña **Accesibilidad** (*Accessibility*), al lado de Estilos; puede estar escondida detrás del botón «»».
4. En la sección «Visor del orden de origen» (*Source Order Viewer*), marca «Mostrar el orden de origen» (*Show source order*).
5. Más arriba, activa «Mostrar el árbol de accesibilidad» (*Show accessibility tree*) y recorre los nodos.

**Qué observar:** con el atajo, el segundo Tab cae directo en «Escríbeme para un encargo»; sin él, hacen falta seis. El contorno grueso del color de acento marca cada parada. El visor numera los elementos en el orden del HTML, y coincide con el orden visual: primero la cabecera, después la presentación, la experiencia, las habilidades, la formación y el proyecto destacado. En el árbol de accesibilidad, el `nav` aparece como `navigation "Principal"` y cada sección con título como `region` con su nombre.

## Enlaces y botones que dicen adónde llevan

Quien usa un lector de pantalla puede pedirle la lista de todos los enlaces de la página (en NVDA, Insert+F7; en VoiceOver, el rotor). Es la forma más rápida de encontrar algo. Pero en esa lista los enlaces aparecen sueltos, sin el párrafo que los rodea.

> **Imagínalo así.** Imagina un edificio donde todos los carteles de las puertas dicen «Entre aquí». Quien conoce el edificio sabe cuál es cuál. Quien llega por primera vez tiene que abrir puerta por puerta. Un enlace que dice «aquí» es ese cartel.

Por eso el criterio 2.4.4 pide que se entienda **adónde lleva cada enlace**. Compara estas dos formas de escribir el mismo enlace. En la lista de enlaces del lector, la primera suena «aquí, enlace» (¿aquí qué?); la segunda, «Ver todos los proyectos, enlace»:

```
Para ver todos mis proyectos, haz clic <a href="proyectos.html">aquí</a>.

<a href="proyectos.html">Ver todos los proyectos</a>.
```

La página de Rocío usa el segundo: «Ver todos los proyectos», «Escríbeme para un encargo». Tres reglas cortas sirven para casi todo. El texto del enlace dice el destino o la acción. Dos enlaces con el mismo texto llevan al mismo lugar. Y el texto visible es el que se usa: quien maneja la computadora con la voz dice «clic en Escríbeme para un encargo» y espera que funcione.

Hay una pregunta que aparece siempre: ¿enlace o botón? La regla es simple. Un **enlace** (`a` con `href`) **lleva a otro lugar**: otra página, otra parte de la misma página, una dirección de correo. Un **botón** (`button`) **hace algo** en la página: enviar un formulario, abrir un menú. «Escríbeme para un encargo» lleva a `contacto.html`, así que es un enlace, aunque tenga forma de botón gracias a la clase `.boton`. El primer botón de verdad de la página aparece en el [capítulo 9](https://aaramirez.github.io/paginas-web/09-formularios.html): «Enviar mensaje», al final del formulario.

## Lo justo de ARIA (la accesibilidad de aplicaciones está en Frontend)

**ARIA** (*Accessible Rich Internet Applications*, aplicaciones de internet enriquecidas y accesibles) es una especificación del W3C que agrega atributos al HTML para dar información extra a los lectores de pantalla. Todos empiezan con `aria-`. Para entenderla hay que saber qué lee el lector de pantalla: no lee los píxeles. El navegador arma, a partir del HTML, un **árbol de accesibilidad** (*accessibility tree*), donde cada elemento tiene un **rol** (*role*, qué es: enlace, título, navegación), un **nombre** (*name*, cómo se llama) y sus **estados** (*states*). ARIA cambia ese árbol. Y nada más: no cambia cómo se ve ni cómo se comporta el elemento.

> **Imagínalo así.** ARIA es como una etiqueta pegada en un frasco. Si el frasco ya dice «sal» en el vidrio, la etiqueta sobra. Si la etiqueta dice «azúcar» y adentro hay sal, es peor que no tener etiqueta. Solo sirve cuando falta información que el frasco no puede dar por sí mismo.

De ahí sale la **primera regla de ARIA**, que el W3C escribe en su nota *Using ARIA*: si hay un elemento de HTML que ya hace lo que necesitas, úsalo en lugar de agregar ARIA. Un `nav` ya dice «navegación»; un `button` ya dice «botón» y responde al teclado. El HTML semántico del capítulo 3 ya hizo casi todo el trabajo. La página de Rocío usa solo tres atributos de ARIA, cada uno para algo que el HTML no puede decir:

```
<nav aria-label="Principal">
  <li><a href="index.html" aria-current="page">Inicio</a></li>

<section aria-labelledby="titulo-experiencia">
  <h2 id="titulo-experiencia">Experiencia</h2>
```

1. **`aria-label`** le da un nombre al elemento, cuando no hay un texto visible que sirva. El lector dice «navegación Principal». Con una sola navegación no es imprescindible, pero si un día Rocío agrega otra en el pie, el nombre las distingue. No pongas «navegación» dentro del nombre: el lector ya la anuncia.
2. **`aria-current="page"`** marca el enlace de la página donde estás. El lector dice «Inicio, enlace, página actual». Y el CSS lo aprovecha para dibujar el recuadro relleno (lo ves abajo), así la marca visual y la que se oye salen del mismo atributo.
3. **`aria-labelledby`** dice que el nombre del elemento está en otro, por su `id`. Una `section` sin nombre no aparece como región en el árbol de accesibilidad; con nombre, se vuelve una región que el lector de pantalla lista junto a la cabecera, la navegación y el contenido principal. Así, quien la escucha puede saltar directo a «Experiencia» o a «Formación».

```
.menu a[aria-current="page"] {
  background: var(--color-acento);
  color: var(--color-acento-texto);
}
```

*Diagrama: **El árbol de accesibilidad, antes y después de ARIA.** Dos columnas con el árbol de la página de inicio. Izquierda, capítulo 7: `banner`; `navigation` sin nombre, con tres enlaces iguales; `main`, y adentro solo títulos y texto, sin regiones. Derecha, capítulo 8: `banner`; `navigation "Principal"`, con el enlace «Inicio» marcado «página actual»; `main` con cuatro `region`: «Experiencia», «Habilidades», «Formación» y «Un proyecto destacado». Entre las dos columnas, tres flechas con los tres atributos que hicieron el cambio. Abajo, en gris: «ARIA cambia el árbol; no cambia cómo se ve ni cómo responde al teclado».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html#08-diagrama-6))

Hasta aquí llega ARIA en una página de contenido. Los menús que se despliegan, los diálogos, las pestañas, los avisos que aparecen sin recargar la página y el foco que hay que mover con código son de las **aplicaciones**, que cambian mientras la persona las usa. Están en el capítulo de accesibilidad de [Frontend](https://aaramirez.github.io/frontend/09-accesibilidad.html). Allí también se explica por qué un `role="button"` en un `div` no lo convierte en botón.

Lighthouse le pone 100 a la página del capítulo 8: pasa todas sus reglas automáticas. Pero habría puesto lo mismo con los `alt` del capítulo 7, con un enlace que lleva a la página equivocada o con un orden del foco absurdo hecho con CSS. La revisión completa tiene tres pasos: la herramienta automática, el recorrido con el teclado y, de vez en cuando, escuchar la página con un lector de pantalla.

> **En la práctica.** En muchos países la accesibilidad ya no es solo una buena práctica. Las leyes y los contratos públicos suelen pedir WCAG en el nivel AA: la Unión Europea, por ejemplo, la exige a los sitios del sector público y, desde junio de 2025, a muchas tiendas en línea por su Acta Europea de Accesibilidad. En el mercado abundan los «widgets de accesibilidad», un botón que se pega con una línea de código y promete arreglar el sitio solo. No reemplazan un marcado correcto: no pueden adivinar qué dice una imagen ni reordenar un HTML desordenado, y muchas personas que usan lectores de pantalla prefieren desactivarlos. Lo que funciona es lo de este capítulo, revisado con Lighthouse o axe, con el teclado y con un lector de pantalla.

## Lo que te llevas

**Si funciona con teclado y con lector de pantalla, funciona mejor para todos.** Una de cada seis personas vive con una discapacidad importante, y todos pasamos por situaciones de un rato que se parecen. WCAG 2.2 traduce esas necesidades en criterios comprobables, ordenados en cuatro principios y tres niveles; AA es lo que se pide casi siempre. En la página de Rocío eso se volvió cosas concretas: el gris suave pasó de 3,10:1 a 5,95:1 con una variable, el color dejó de ser la única pista, los textos alternativos dicen cómo es cada trabajo en lugar de repetir su título, el foco se ve con un contorno de 3 px, un enlace para saltar evita el menú en cada página, los enlaces dicen adónde llevan y tres atributos de ARIA nombran la navegación, la página actual y las secciones. Lighthouse le da 100, pero no lee los `alt` ni recorre la página como una persona: esa parte te toca a ti. En el capítulo siguiente, el formulario de contacto, donde cada campo necesita su etiqueta.

## Pruébate

### Pruébate

- **¿Cuál es la relación de contraste mínima para el texto normal según el criterio 1.4.3, y cuál para el texto grande?**
  Respuesta: 4,5:1 para el texto normal y 3:1 para el texto grande (18 puntos, unos 24 px, o 14 puntos en negrita).
- **El gris `#9a8d85` sobre `#fffaf5` da 3,10:1. ¿Lo podría usar Rocío en un título grande de 28 px? ¿Y en las fechas, de unos 15 px?**
  Respuesta: En el título sí: 3,10:1 supera el 3:1 que se pide al texto grande. En las fechas no: son texto normal y necesitan 4,5:1.
- **Una cinta decorativa sin información está junto al título «Experiencia». ¿Qué `alt` lleva, y por qué no conviene quitarle el atributo?**
  Respuesta: `alt=""`, vacío, para que el lector de pantalla la salte. Sin el atributo, muchos lectores leen el nombre del archivo.
- **¿Por qué el enlace «Saltar al contenido» se esconde corriéndolo fuera de la pantalla y no con `display: none`?**
  Respuesta: Porque un elemento con `display: none` no puede recibir el foco: el atajo nunca aparecería al pulsar Tab.
- **¿Qué cambia en la página al agregar `aria-label="Principal"` al `nav`? ¿Se ve distinta?**
  Respuesta: Cambia el árbol de accesibilidad: la navegación recibe el nombre «Principal» y el lector dice «navegación Principal». A la vista no cambia nada, porque ARIA no cambia cómo se ve ni cómo se comporta el elemento.
- **Lighthouse le da 100 a una página. ¿Puede tener todavía problemas de accesibilidad? Da un ejemplo de la página de Rocío.**
  Respuesta: Sí. Lighthouse comprueba reglas automáticas. Con `alt="Retrato de Rocío Andrade"` la auditoría de imágenes pasa igual, aunque el texto no dice cómo es la ilustración; tampoco juzga si el orden del foco tiene sentido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cambia en WCAG 3, el borrador que prepara el W3C, y por qué propone otra forma de medir el contraste?
   Pista: busca «WCAG 3 working draft» y «APCA contrast».
2. ¿Por qué el daltonismo rojo y verde es mucho más común en hombres que en mujeres?
   Pista: busca «herencia ligada al cromosoma X daltonismo».
3. ¿Qué son el modo de exploración y el modo de foco de un lector de pantalla como NVDA?
   Pista: busca «NVDA browse mode focus mode».
4. ¿Qué es una línea braille y cómo se conecta a una computadora o a un teléfono?
   Pista: busca «pantalla braille refrescable».
5. ¿Qué leyes de accesibilidad web rigen en tu país, y a qué sitios obligan?
   Pista: busca el nombre de tu país junto a «accesibilidad web ley WCAG».

## Para saber más

### Para saber más

- [WCAG 2 at a Glance](https://www.w3.org/WAI/standards-guidelines/wcag/glance/) · el resumen de las pautas en una página, del W3C, en inglés
- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) · la norma completa, con todos los criterios, en inglés
- [Understanding Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · por qué 4,5:1 y cómo se mide, en inglés
- [An alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) · el árbol de decisión del W3C para los textos alternativos, en inglés
- [Using ARIA](https://www.w3.org/TR/using-aria/) · la nota del W3C con la primera regla de ARIA, en inglés
- [WebAIM: Contrast Checker](https://webaim.org/resources/contrastchecker/) · una calculadora de contraste en línea, gratuita y sin registro, en inglés

---

# Formularios en HTML puro

*Hasta ahora, la página de contacto de Rocío Andrade tenía solo un enlace a su correo. Funciona si quien la visita tiene un programa de correo configurado, y aun así Rocío recibe mensajes sin el tipo de encargo, sin fecha y sin presupuesto. Este capítulo convierte esa página en un formulario: cada campo con su etiqueta, el tipo de entrada que abre el teclado correcto en el teléfono, y la validación que el navegador hace solo, sin una línea de JavaScript. Al final lo envías de verdad a un servicio de prueba y miras en las herramientas del navegador qué viajó y cómo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/09-formularios.html.

En el capítulo anterior, la página personal quedó lista para que la use cualquiera: con el teclado, con un lector de pantalla, con poca visión. Le falta una cosa que casi todas las páginas personales tienen: una forma de que alguien escriba. Hasta ahora, `contacto.html` tenía un enlace `mailto:` que abre el programa de correo de quien hace clic. Si esa persona no tiene uno configurado (pasa mucho en computadores de trabajo o prestados), el clic no hace nada. Y cuando sí funciona, Rocío recibe correos como «hola, ¿cuánto cobras?», sin saber si es un libro o un cartel, ni para cuándo.

Un formulario resuelve las dos cosas. Pide lo que Rocío necesita saber, en el orden en que lo necesita, y no deja enviar el mensaje hasta que lo obligatorio esté completo. Lo mejor: todo eso lo hace el navegador con HTML puro. En este capítulo no escribes JavaScript.

> **Imagínalo así.** Piensa en el formulario en papel de una ventanilla. Cada casilla tiene un rótulo impreso al lado («Nombre», «Correo»), algunas son para marcar con una equis y otras para escribir, y las que van juntas están dentro de un recuadro con título. Antes de recibirlo, la persona de la ventanilla le echa un vistazo: «le falta la firma», «esta fecha ya pasó». Esa revisión rápida evita ir y volver. Pero cuando el formulario llega a la oficina de atrás, alguien lo revisa otra vez con cuidado, porque la ventanilla puede equivocarse o alguien pudo saltársela. Un formulario web funciona igual: el navegador es la ventanilla y el servidor, la oficina de atrás.

La carpeta de este capítulo es `cap09_formularios/` del proyecto `pagina-personal`. Ábrela al lado del texto y compárala con `cap08_accesibilidad_del_marcado/`: cambian `contacto.html`, que ahora tiene el formulario, y `css/estilos.css`, que agrega un bloque «Formulario» al final.

## `form`, `action` y `method`: adónde van los datos

Un **formulario** (*form*) es un grupo de campos que viajan juntos a un mismo destino. En HTML es el elemento `form`, y lo que va dentro (cajas de texto, listas, casillas y un botón) son sus **controles** (*form controls*). El de Rocío empieza así:

```
<form class="formulario" action="https://httpbin.org/post" method="post">
  …los campos…
  <p><button class="boton" type="submit">Enviar mensaje</button></p>
</form>
```

Dos atributos deciden el viaje:

- `action` es la dirección del destinatario: el URL al que el navegador manda los datos. Si falta, los manda a la misma página.
- `method` es la forma de enviarlos. Con `get`, los datos se pegan al final del URL, después de un `?`, como en un buscador: `https://ejemplo.com/buscar?q=ilustradora`. Con `post`, viajan dentro del cuerpo de la petición, sin verse en la barra de direcciones.

Una regla sencilla: **GET** (*obtener*) para pedir algo, como una búsqueda que se puede guardar en favoritos o compartir; **POST** (*publicar*, *enviar*) para mandar algo que cambia cosas del otro lado, como un mensaje, un pedido o una inscripción. Un mensaje de contacto es POST: no tiene sentido que quede en el historial del navegador ni en un enlace compartido. (Qué más pasa en una petición, con sus encabezados y sus códigos de respuesta, está en [HTTP a fondo](https://aaramirez.github.io/backend/02-http-a-fondo.html), del curso «Backend y APIs».)

¿Y qué viaja exactamente? Cada campo con un atributo `name` aporta una pareja **nombre=valor**. El navegador las une con `&` y cambia los caracteres especiales por códigos: el espacio se vuelve `+`, la í se vuelve `%C3%AD` y la arroba, `%40`. Ese formato se llama `application/x-www-form-urlencoded`, y es el que usan los formularios si no se les dice otra cosa. Con cuatro campos de Rocío, el cuerpo del mensaje queda así:

```
nombre=Roc%C3%ADo+Andrade&correo=rocio%40rocioandrade.example&tipo=cartel&presupuesto=500-2000
```

Fíjate en lo que **no** aparece: el texto de las etiquetas, el `id` de cada campo, el CSS. Solo viajan los `name` y lo que la persona escribió o eligió. Un campo sin `name` no viaja, aunque esté lleno: es el error más común cuando un formulario «no manda nada».

¿Por qué `https://httpbin.org/post`? Porque una página estática, como la de Rocío, no tiene un programa propio que reciba mensajes: es solo un montón de archivos (eso lo verás en el [capítulo 10](https://aaramirez.github.io/paginas-web/10-publicar.html)). **httpbin** es un servicio público y gratuito para probar peticiones: no guarda nada y responde con un texto que repite lo que recibió. Sirve para ver el viaje completo sin montar un servidor. En la página real de Rocío, `action` apuntaría a un servicio de formularios, como verás al final del capítulo.

*Diagrama: **El viaje de un formulario.** Tres participantes con sus líneas de vida: la persona, el navegador y el servidor de httpbin.org. ① La persona llena los campos y pulsa «Enviar mensaje». ② El navegador revisa cada campo con sus reglas; si alguno falla, el viaje se detiene ahí: marca el primer campo con error, le pone el foco y muestra un mensaje, sin que nada salga del computador. ③ Si todo está bien, arma las parejas nombre=valor y las envía con POST al URL de `action`. ④ El servidor responde, y el navegador muestra la respuesta como una página nueva. A la derecha, dos franjas: «en tu computador» para los pasos ① y ②, y «por la red» para ③ y ④.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/09-formularios.html#09-diagrama-1))

Ese paso ② es el tema de la mitad de este capítulo: el navegador revisa **antes** de enviar, en tu computador, y por eso los errores aparecen al instante.

## `label`: cada campo con su nombre

Un campo de texto vacío es una caja en blanco. Para saber qué escribir, necesita un rótulo, y en HTML el rótulo es el elemento `label`. Se conecta con su campo de una de dos formas.

La primera, con `for` e `id`: el `for` del `label` lleva el mismo valor que el `id` del campo.

```
<label for="correo">Tu correo *</label>
<input id="correo" name="correo" type="email" autocomplete="email" required>
```

La segunda, envolviendo el campo dentro del `label`, como en los botones de opción del presupuesto:

```
<label><input type="radio" name="presupuesto" value="500-2000"> De 500 a 2.000 USD</label>
```

¿Qué gana la persona con esa conexión? Tres cosas. Al hacer clic en el texto del rótulo, el foco va al campo (en una casilla de verificación, el clic en el texto la marca, y así el blanco para el dedo es mucho más grande). El lector de pantalla, al llegar al campo, dice su nombre: «Tu correo, asterisco, obligatorio, editar texto». Y las herramientas de voz pueden encontrarlo: quien dice «clic en Tu correo» llega al campo correcto. En el lenguaje del [capítulo 8](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html), el `label` le da al campo su **nombre accesible** (*accessible name*).

Dos tentaciones que conviene evitar. La primera es usar solo el texto de ejemplo dentro del campo, el atributo `placeholder`, como rótulo: desaparece en cuanto la persona empieza a escribir, suele tener poco contraste y muchos lectores de pantalla no lo leen como nombre. La segunda es poner el rótulo en un párrafo suelto, sin `label`: se ve igual, pero el campo queda sin nombre.

El atributo `autocomplete` es un regalo pequeño: le dice al navegador qué dato va en ese campo (`name`, `email`, `tel`), y el navegador ofrece llenarlo con lo que ya tiene guardado. En un teléfono, eso ahorra escribir el correo letra por letra.

*Diagrama: **Anatomía de un campo.** Al centro, el campo del correo de Rocío con su rótulo encima. Varias flechas señalan sus partes. A la izquierda, el `label` con `for="correo"`, unido por una línea punteada al `id="correo"` del campo: es el par que da el nombre accesible. Arriba a la derecha, `type="email"`: el teclado y la revisión del formato. En medio a la derecha, `required` y `autocomplete="email"`. Abajo, `name="correo"` destacado, con una flecha hacia una etiqueta de equipaje que dice `correo=rocio%40rocioandrade.example`: lo único que viaja. Al pie: «sin `name` no viaja; sin `label` no tiene nombre».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/09-formularios.html#09-diagrama-2))

## Tipos de entrada: texto, correo, número, fecha, casillas y opciones

El elemento `input` es una navaja suiza: con el atributo `type` cambia por completo. El formulario de Rocío usa casi todos los tipos que necesita una página personal:

| Campo de Rocío | Elemento y tipo | Qué hace el navegador |
|---|---|---|
| Tu nombre | `input type="text"` | Una línea de texto libre |
| Tu correo | `input type="email"` | Revisa que tenga forma de correo y, en el teléfono, muestra un teclado con @ |
| Tu teléfono | `input type="tel"` | Muestra el teclado numérico del teléfono; no revisa el formato |
| Tipo de encargo | `select` con sus `option` | Una lista desplegable de opciones cerradas |
| Presupuesto | `input type="radio"` | Botones de opción: se elige uno solo del grupo |
| ¿Para cuándo? | `input type="date"` | Un calendario para elegir la fecha |
| Tu mensaje | `textarea` | Texto de varias líneas |
| Acepto | `input type="checkbox"` | Una casilla que se marca o no |

Algunos detalles que no son evidentes. Los **botones de opción** (*radio buttons*) forman grupo porque comparten el mismo `name`; por eso solo se puede marcar uno, y lo que viaja es el `value` del elegido (`presupuesto=500-2000`). La **casilla de verificación** (*checkbox*) sin `value` envía `on` cuando está marcada, y no envía nada cuando no lo está. En la lista desplegable, la primera opción tiene `value=""`: así «Elige uno» cuenta como vacío y `required` puede exigir una elección de verdad.

El tipo `tel` sorprende: no revisa nada. Los números de teléfono del mundo tienen tantos formatos (con prefijo de país, con paréntesis, con extensiones) que el navegador no se arriesga. Lo que sí hace es pedirle al teléfono su teclado de marcar. Tampoco conviene `type="number"` para un teléfono: está pensado para cantidades, puede mostrar flechitas para subir y bajar el valor y no acepta el `+` del prefijo.

Hay más tipos para otras páginas: `url` para una dirección web, `search` para un buscador, `password` para claves (oculta lo que se escribe), `number` para cantidades, `range` para un deslizador y `color` para elegir un color. Y si algún navegador viejo no conoce un tipo, lo trata como `text`: el formulario sigue funcionando.

*Diagrama: **Cada tipo, su teclado y su revisión.** Una tabla de cinco filas: `text`, `email`, `tel`, `number` y `date`. Tres columnas: un dibujo pequeño del teclado que muestra un teléfono (letras; letras con @ y punto a la vista; teclado de marcar; números; un calendario en lugar de teclado), lo que el navegador revisa solo (nada; que haya algo antes y después de la @; nada; que sea un número; que sea una fecha real) y dónde lo usa el formulario de Rocío (`number` no lo usa). La fila de `tel` lleva una nota: «no revisa: para eso, `pattern`».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/09-formularios.html#09-diagrama-3))

> **Laboratorio interactivo: El teclado del teléfono según el tipo de campo**
>
> Elige un `type` y mira el teclado que mostraría un teléfono, la línea de HTML que resulta y lo que el navegador revisa con ese tipo. El teclado es un dibujo simulado: cada teléfono y cada teclado instalado lo dibujan a su manera. Abajo hay un campo real con ese tipo; si abres esta página en tu teléfono y lo tocas, ves el teclado de verdad.
>
> El teclado de la izquierda es un dibujo simulado, parecido a los de Android e iOS: cada teléfono y cada teclado instalado lo dibujan a su manera.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/09-formularios.html#09-lab-2

## Validación nativa: `required`, `pattern`, `min`, `max`

**Validar** (*validate*) es revisar que un dato cumple las reglas antes de aceptarlo. Los navegadores traen una revisión incorporada, la **validación nativa** (*built-in form validation*, o *constraint validation* en la especificación), que se activa con atributos. El formulario de Rocío usa estos:

- `required`: el campo no puede quedar vacío. En una lista, exige elegir una opción con valor; en una casilla, que esté marcada; en un grupo de botones de opción, que haya uno elegido.
- `minlength` y `maxlength`: cuántos caracteres como mínimo y como máximo. El nombre pide al menos 2; el mensaje, entre 20 y 2.000.
- `min` y `max`: el valor más bajo y el más alto, para números y fechas. La fecha de entrega lleva `min="2026-01-01"`.
- `type`: el propio tipo es una regla. `email` exige algo con forma de correo.
- `pattern`: una plantilla que el texto tiene que cumplir completo.

El atributo `pattern` merece una mirada lenta, porque es el único que parece jeroglífico. El del teléfono de Rocío es este:

```
<input id="telefono" name="telefono" type="tel" autocomplete="tel"
       pattern="[0-9 +\(\)\-]{7,20}" aria-describedby="ayuda-telefono">
```

Se lee así: los corchetes `[ ]` dicen «uno de estos caracteres»: un dígito del 0 al 9, un espacio, un `+`, un paréntesis que abre, uno que cierra o un guion. Las llaves `{7,20}` dicen «entre 7 y 20 de ellos». Y el navegador exige que **todo** el texto cumpla, no solo un pedazo. Así, `+57 (300) 000-0000` pasa y `abc1234` no. Esa plantilla es una **expresión regular** (*regular expression*), un pequeño lenguaje para describir textos; no necesitas aprenderlo para tu página, basta con entender esta.

¿Y las barras invertidas antes de los paréntesis y del guion? Hoy el navegador compila `pattern` con la bandera `v` de las expresiones regulares, y en ese modo esos caracteres tienen que ir escapados con `\` cuando son literales; sin escapar, el patrón queda inválido y el navegador lo ignora en silencio (MDN lo documenta en la página del atributo `pattern`).

Cuando un campo vacío no es obligatorio, como el teléfono, el `pattern` no se revisa: vacío está bien. Solo se revisa si la persona escribió algo.

¿Qué pasa al pulsar «Enviar mensaje» con algo mal? El navegador no envía nada. Busca el primer campo que no cumple, le pone el foco, lo desplaza a la vista y muestra al lado una burbuja con el motivo. Estos son los mensajes reales que dio Chrome en español, en esta máquina, para los campos de Rocío:

| Lo que se escribió | Regla que falla | Mensaje de Chrome |
|---|---|---|
| Nombre vacío | `required` | «Completa este campo» |
| Correo `rocio` | `type="email"` | «Incluye un signo "@" en la dirección de correo electrónico. La dirección "rocio" no incluye el signo "@".» |
| Correo `rocio@` | `type="email"` | «Introduce texto detrás del signo "@". La dirección "rocio@" está incompleta.» |
| Teléfono `abc1234` | `pattern` | «Utiliza un formato que coincida con el solicitado» |
| Fecha `2025-12-01` | `min` | «El valor debe ser igual o posterior a 01/01/2026.» |
| Tipo de encargo sin elegir | `required` | «Selecciona un elemento de la lista» |
| Casilla sin marcar | `required` | «Selecciona esta casilla de verificación si quieres continuar» |

Los mensajes los escribe el navegador, en el idioma del navegador: Firefox y Safari dicen lo mismo con otras palabras. Un detalle curioso de `minlength`: el navegador lo revisa solo cuando el texto lo escribió una persona. Si el valor llega puesto por un programa, no lo cuenta. Lo vas a ver en el laboratorio.

> **Laboratorio interactivo: Validación nativa: el formulario de contacto de Rocío**
>
> Es una copia del formulario de `contacto.html`, con los mismos campos y atributos. Escribe datos inválidos (o usa los botones para llenarlo) y pulsa «Enviar mensaje»: el navegador muestra su propio mensaje en el primer campo con error. La tabla de abajo muestra, para cada campo, si es válido, qué regla falla y el mensaje exacto de tu navegador. Activa `novalidate` para ver qué pasa sin la revisión. Aquí no se envía nada: si todo está bien, el laboratorio te muestra lo que viajaría.
>
> El mismo formulario de `cap09_formularios/contacto.html`. Los mensajes de la tabla y de la burbuja los escribe tu navegador, en su idioma. Nada sale de esta página: el envío es simulado.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/09-formularios.html#09-lab-1

Por dentro, cada campo lleva un objeto llamado `validity` con una lista de preguntas de sí o no: ¿falta el valor? (`valueMissing`), ¿no tiene la forma del tipo? (`typeMismatch`), ¿no cumple el patrón? (`patternMismatch`), ¿es muy corto? (`tooShort`), ¿está por debajo del mínimo? (`rangeUnderflow`), y otras. Si todas son «no», `valid` es «sí». Las herramientas del navegador te dejan hacer esas preguntas directamente, sin programar nada.

### Práctica (en el navegador): Pregúntale a un campo por qué no es válido, en la Consola

Vas a abrir el formulario de Rocío con doble clic y a consultar su validación en la Consola (*Console*) de las herramientas del desarrollador. No hace falta internet.

1. Abre `cap09_formularios/contacto.html` con doble clic. Abre las herramientas con F12 (en macOS, Cmd+Opción+I) y ve a la pestaña Consola.
2. Escribe `abc1234` en el campo del teléfono. En la Consola, escribe esta línea y pulsa Enter:

```
document.querySelector("#telefono").validity
```

3. Despliega el objeto con el triángulo y busca cuál de las propiedades está en `true`.
4. Pregunta el mensaje que mostraría el navegador:

```
document.querySelector("#telefono").validationMessage
```

5. Ahora escribe una sola letra en «Tu nombre», por ejemplo `R`, y repite las dos líneas cambiando `#telefono` por `#nombre`.
6. Por último, pregunta por el formulario entero:

```
document.querySelector("form").checkValidity()
```

**Qué observar:** en el teléfono, `patternMismatch` está en `true` y `valid` en `false`, y el mensaje es el mismo que muestra la burbuja («Utiliza un formato que coincida con el solicitado», en Chrome en español). En el nombre con una letra, la que se enciende es `tooShort`, porque lo escribiste tú; si el valor lo pusiera un programa, `minlength` no contaría. `checkValidity()` responde `false` mientras quede un campo obligatorio vacío: es la misma revisión que hace el navegador al pulsar «Enviar mensaje». En Firefox, la Consola funciona igual y los mensajes cambian de palabras.

## Mensajes de error y las pseudoclases `:invalid` y `:user-invalid`

La burbuja del navegador tiene ventajas: aparece sola, en el idioma de la persona, junto al campo y con el foco puesto, y los lectores de pantalla la anuncian. También tiene límites: no se puede cambiar su aspecto con CSS, desaparece a los pocos segundos y dice el problema en términos generales. «Utiliza un formato que coincida con el solicitado» no explica cuál es el formato.

Por eso el formulario de Rocío agrega una ayuda visible debajo del teléfono y la conecta con el campo:

```
<small id="ayuda-telefono">Solo números, espacios, +, paréntesis y guiones.</small>
```

El atributo `aria-describedby="ayuda-telefono"` del campo apunta a ese texto: el lector de pantalla lo lee después del nombre del campo, y quien ve la pantalla lo tiene a la vista antes de equivocarse. Es la mejor clase de mensaje de error: el que evita el error. Si además le pones un atributo `title` a un campo con `pattern`, muchos navegadores agregan ese texto a la burbuja. Para cambiar el texto de la burbuja por completo hace falta JavaScript (la función `setCustomValidity`), y eso es tema del curso de [JavaScript](https://aaramirez.github.io/javascript/temario.html).

Y aquí entra el CSS. Desde el [capítulo 4](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html) conoces las **pseudoclases** (*pseudo-classes*), como `:hover` o `:focus-visible`: palabras que seleccionan un elemento según su estado. Para los formularios hay varias:

- `:invalid` selecciona todo campo que hoy no cumple sus reglas. `:valid`, todo el que sí.
- `:user-invalid` selecciona el campo que no cumple **después de que la persona lo tocó**: escribió y salió del campo, o intentó enviar el formulario. `:user-valid` es su par.
- `:required` y `:optional` seleccionan según tengan `required` o no.

La diferencia entre las dos primeras importa mucho. Un formulario recién abierto tiene todos sus campos obligatorios vacíos, así que todos son `:invalid` desde el primer instante. Si pintas `:invalid` de rojo, la persona abre la página de contacto y la ve llena de errores antes de escribir una sola letra: es como si la ventanilla te regañara al entrar. Con `:user-invalid`, el borde rojo aparece solo donde la persona ya pasó y se equivocó. Por eso el CSS de Rocío dice:

```
/* Marca el error solo después de que la persona tocó el campo. */
.formulario :user-invalid { border-color: #c62828; }
```

`:user-invalid` funciona en Chrome, Edge, Firefox y Safari desde noviembre de 2023 (MDN lo marca como *Baseline*, disponible en todos los navegadores principales). Antes de esa fecha, lograr ese efecto exigía JavaScript.

Una última regla de accesibilidad: el error no puede ser solo un color. Quien no distingue el rojo, o quien usa un lector de pantalla, no ve un borde. Las pautas WCAG lo piden en el criterio 3.3.1, «Identificación de errores»: el error se describe con texto. En el formulario de Rocío, el texto lo pone la burbuja y la ayuda bajo el teléfono; el borde rojo es un refuerzo.

*Diagrama: **`:invalid` o `:user-invalid`: cuándo se pinta el error.** Una línea de tiempo horizontal con cuatro momentos del campo «Tu correo»: la página se abre (vacío), la persona escribe `rocio`, sale del campo, y corrige a `rocio@rocioandrade.example`. Dos filas debajo. En la fila `:invalid`, el campo está rojo desde el primer momento, con una nota naranja: «error antes de escribir». En la fila `:user-invalid`, el campo está neutro al abrir y mientras escribe, se pone rojo al salir con `rocio`, y vuelve a neutro al corregir. Al pie, la regla de Rocío: `.formulario :user-invalid { border-color: #c62828; }`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/09-formularios.html#09-diagrama-4))

## Agrupar con `fieldset` y `legend`

Algunos campos solo tienen sentido juntos. Los tres botones de opción del presupuesto dicen «Menos de 500 USD», «De 500 a 2.000 USD» y «Más de 2.000 USD», pero ¿500 dólares de qué? El título del grupo es lo que les da sentido. Para eso están `fieldset`, el recuadro que agrupa, y `legend`, su título:

```
<fieldset>
  <legend>Presupuesto aproximado</legend>
  <label><input type="radio" name="presupuesto" value="menos-500"> Menos de 500 USD</label>
  <label><input type="radio" name="presupuesto" value="500-2000"> De 500 a 2.000 USD</label>
  <label><input type="radio" name="presupuesto" value="mas-2000"> Más de 2.000 USD</label>
</fieldset>
```

En la pantalla, el navegador dibuja un borde con la leyenda incrustada arriba (el CSS de Rocío solo le cambia el color y redondea las esquinas). Para un lector de pantalla, el cambio es mayor: al entrar al grupo dice «Presupuesto aproximado, grupo», y en cada opción repite de qué se trata. Sin el `fieldset`, la persona oiría «De 500 a 2.000 USD, botón de opción, 2 de 3» sin saber qué está eligiendo.

¿Cuándo usarlo? Siempre para un grupo de botones de opción o de casillas que responden a una misma pregunta. En formularios largos, también para separar bloques: «Tus datos», «Tu proyecto». Un formulario de cuatro campos sueltos no lo necesita. Y un detalle útil: un `fieldset` con el atributo `disabled` desactiva de un golpe todos los campos que contiene.

## Lo que el navegador no puede validar: la validación en el servidor está en Backend y APIs

Hasta aquí, el navegador hizo de ventanilla. Ahora la parte que más se olvida: **esa revisión se puede saltar**. Cualquiera puede abrir el panel Elementos, borrar el `required` de un campo y enviar. Puede agregar `novalidate` al formulario, como en el laboratorio. O puede no usar el formulario en absoluto, y mandar los datos directo al URL de `action` desde la terminal. Esto es lo que respondió httpbin al recibir un nombre de una letra, un correo que no es correo y un mensaje de cuatro letras, enviados con `curl`:

```
# Windows (PowerShell)
curl.exe -s https://httpbin.org/post -d "nombre=R" -d "correo=no-es-un-correo" -d "mensaje=Hola"

# macOS y Linux
curl -s https://httpbin.org/post -d "nombre=R" -d "correo=no-es-un-correo" -d "mensaje=Hola"
```

La parte de la respuesta que importa:

```
  "form": {
    "correo": "no-es-un-correo",
    "mensaje": "Hola",
    "nombre": "R"
  },
```

El servidor lo recibió todo, porque httpbin no revisa nada. Ninguna regla del HTML viajó con los datos: `required`, `pattern` y `minlength` existen solo en la página. Por eso la regla es doble. La validación del navegador es para **la persona**: le avisa al instante y le ahorra un viaje. La del servidor es para **el sistema**: vuelve a revisar todo, porque es lo único que no se puede saltar. Eso se programa en el servidor, y está en el curso [«Backend y APIs»](https://aaramirez.github.io/backend/temario.html).

Hay cosas que el navegador ni siquiera puede intentar. Puede revisar que un correo tenga forma de correo, pero no que exista ni que sea de quien lo escribe. No sabe si ese teléfono contesta, si el mensaje es publicidad o si la misma persona ya escribió cien veces en un minuto. Todo eso necesita a alguien del otro lado.

*Diagrama: **La ventanilla y la oficina de atrás.** Dos columnas. A la izquierda, «el navegador (para la persona)»: campo vacío, forma de correo, patrón del teléfono, largo del mensaje, fecha mínima, con una marca verde cada uno, y abajo «se salta con las herramientas, con `novalidate` o con `curl`», en naranja. A la derecha, «el servidor (para el sistema)»: las mismas cinco reglas, otra vez, y además «¿el correo existe?», «¿es publicidad?», «¿cuántos mensajes por minuto?», «guardar y avisar a Rocío». Entre las dos, una flecha con las parejas nombre=valor, sin ninguna de las reglas: «las reglas del HTML no viajan».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/09-formularios.html#09-diagrama-5))

### Práctica (en el navegador): Envía el formulario de verdad y mira la petición en la pestaña Red

Vas a enviar el formulario de Rocío a httpbin.org, el servicio de prueba, y a ver en la pestaña Red (*Network*) qué viajó y cómo. Necesitas internet. No pongas datos reales: httpbin no guarda nada, pero es un servicio público.

1. Abre `cap09_formularios/contacto.html` con doble clic y abre las herramientas (F12). Ve a la pestaña Red y marca la casilla **Conservar registro** (*Preserve log*), para que la lista no se borre al cambiar de página.
2. Llena el formulario con datos inventados: un nombre, un correo como `prueba@ejemplo.com`, un tipo de encargo, un presupuesto, un mensaje de al menos 20 caracteres, y marca la casilla. Pulsa «Enviar mensaje».
3. En la lista de Red, haz clic en la petición llamada `post`. En **Encabezados** (*Headers*), mira el método y el código de estado. Abajo, en los encabezados de la petición, busca `Content-Type` y `Origin`.
4. Abre la pestaña **Carga útil** (*Payload*): ahí están los datos del formulario. Prueba el botón que alterna entre la vista decodificada y el código fuente.
5. Mira la página que quedó en la pantalla: es la respuesta de httpbin.

**Qué observar:** el método es `POST`, el estado `200` y el `Content-Type`, `application/x-www-form-urlencoded`. En la Carga útil aparece una línea por cada campo con `name`; el campo de la fecha y el del teléfono viajan aunque estén vacíos, y la casilla viaja como `acepto: on`. En el código fuente se ven los `+` y los `%40` del formato. `Origin` dice `null` porque la página se abrió desde un archivo y no desde un sitio. Al enviarlo desde Chrome en esta máquina, la respuesta de httpbin incluyó, entre otras cosas:

```
  "form": {
    "acepto": "on",
    "correo": "rocio@rocioandrade.example",
    "fecha": "2027-03-15",
    "mensaje": "Quiero un cartel para el mercado de flores de mi barrio.",
    "nombre": "Rocío Andrade",
    "presupuesto": "500-2000",
    "telefono": "300 000 0000",
    "tipo": "cartel"
  },
```

Si el formulario no se envía, el navegador te está avisando de un campo con error: lee la burbuja. httpbin es un servicio gratuito y a veces responde lento o con un error 502; si pasa, espera un momento y vuelve a intentarlo.

> **En la práctica.** En una página personal de verdad, el `action` no apunta a httpbin, sino a un servicio que recibe el formulario, lo guarda y te avisa por correo. Hay varios en el mercado, por ejemplo Formspree o los formularios de Netlify (Netlify Forms), que se activan con un atributo en el HTML si publicas allí, y muchos tienen un plan gratuito con un tope de mensajes al mes. Todos piden crear una cuenta, y todos hacen la parte de la «oficina de atrás»: vuelven a revisar los datos y filtran la publicidad automática. El HTML del formulario no cambia: el mismo `form` con sus `label`, sus tipos y su validación funciona con cualquiera de ellos. Lo que cambia es una línea, la del `action`.

## Lo que te llevas

**Usar lo que el navegador ya sabe hacer antes de escribir código.** Un formulario es un `form` con un destino (`action`) y una forma de viajar (`method`): POST para mandar un mensaje. Solo viajan los campos con `name`, como parejas nombre=valor. Cada campo lleva un `label` conectado, que le da nombre en la pantalla y en el lector de pantalla. El `type` correcto abre el teclado correcto y agrega una revisión gratis. Con `required`, `minlength`, `min`, `max` y `pattern`, el navegador no deja enviar hasta que todo cumple, y muestra el motivo en su propio idioma. Con `:user-invalid`, el error se pinta solo después de que la persona tocó el campo, y siempre con un texto además del color. Los grupos de opciones van en un `fieldset` con su `legend`. Y todo esto es para ayudar a la persona: el servidor vuelve a revisar, porque cualquiera se puede saltar la ventanilla. En el capítulo siguiente, la página de Rocío sale de tu computador y queda publicada en internet, gratis.

## Pruébate

### Pruébate

- **Llenaste un formulario, pulsaste «Enviar» y en httpbin no aparece el teléfono, aunque lo escribiste. ¿Qué es lo primero que revisas?**
  Respuesta: Que el campo tenga un atributo `name`. Solo viajan los campos con `name`; el `id` y el `label` no se envían.
- **¿Por qué el formulario de contacto usa `method="post"` y no `get`?**
  Respuesta: Porque manda un mensaje, no pide una página. Con GET, los datos irían pegados al URL y quedarían en el historial y en cualquier enlace compartido; con POST viajan dentro del cuerpo de la petición.
- **¿Qué ganan una persona con lector de pantalla y una persona con el dedo grande cuando la casilla «Acepto…» tiene su `label` conectado?**
  Respuesta: El lector de pantalla dice el texto del rótulo al llegar a la casilla, y el clic o el toque en el texto también marca la casilla, así que el blanco es mucho más grande.
- **El campo del teléfono no es obligatorio. Si alguien lo deja vacío, ¿falla el `pattern`?**
  Respuesta: No. El `pattern` solo se revisa cuando el campo tiene algo escrito; vacío es válido si no lleva `required`.
- **¿Por qué el CSS de Rocío usa `:user-invalid` y no `:invalid` para el borde rojo?**
  Respuesta: Porque `:invalid` se aplica desde que la página se abre a todos los campos obligatorios vacíos, y la persona vería errores antes de escribir. `:user-invalid` solo marca el campo después de que la persona lo tocó o intentó enviar.
- **Si el navegador ya revisa todo, ¿para qué validar en el servidor?**
  Respuesta: Porque la revisión del navegador se puede saltar (borrando atributos, con `novalidate` o enviando directo con `curl`) y no puede saber cosas como si el correo existe. El servidor es lo único que no se puede saltar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el tipo de codificación `multipart/form-data` y por qué un formulario que sube una imagen lo necesita en lugar del formato de siempre?
   Pista: busca el atributo `enctype` del elemento `form` en MDN.
2. ¿Qué hace el atributo `inputmode` y en qué se diferencia de cambiar el `type` de un campo?
   Pista: busca «inputmode MDN».
3. ¿Qué es un CAPTCHA, qué significa la sigla y por qué muchos servicios de formularios lo agregan?
   Pista: busca «CAPTCHA prueba de Turing».
4. ¿Qué es la técnica del «tarro de miel» (*honeypot*) contra los mensajes automáticos en un formulario?
   Pista: busca «honeypot form spam».
5. ¿Qué dice la ley de protección de datos de tu país sobre pedir un correo o un teléfono en un formulario, y por qué Rocío pide una casilla de aceptación?
   Pista: busca «ley de protección de datos personales» y el nombre de tu país.

## Para saber más

### Para saber más

- [Formularios web: trabajar con datos del usuario](https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms) · el módulo de MDN para aprender formularios desde cero
- [Validación de formularios del lado del cliente](https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms/Form_validation) · los atributos de validación y sus límites, de MDN
- [El atributo pattern](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/pattern) · cómo se compila el patrón, con la bandera v, en inglés
- [:user-invalid](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:user-invalid) · la pseudoclase y en qué navegadores funciona, en inglés
- [Forms tutorial](https://www.w3.org/WAI/tutorials/forms/) · el tutorial de formularios accesibles del W3C: etiquetas, grupos y mensajes, en inglés
- [httpbin.org](https://httpbin.org/) · el servicio público de prueba que devuelve lo que recibe

---

# Publicar gratis un sitio estático

*La página de Rocío Andrade ya está completa, pero vive en una carpeta de su computador: nadie más la puede ver. Este capítulo la saca a internet sin pagar nada. Primero, qué hace un servidor con una página estática como esta. Después, lo mínimo de Git para subirla a GitHub, GitHub Pages paso a paso y la alternativa de arrastrar la carpeta a Netlify. Al final, un dominio propio con HTTPS y una revisión antes de publicar: enlaces rotos, peso de las imágenes y accesibilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/10-publicar.html.

Durante nueve capítulos, la página de Rocío creció en una carpeta: tres páginas HTML, una hoja de estilos y unas imágenes. Se abre con doble clic y se ve bien. Pero la dirección que muestra el navegador empieza con `file:///C:/Users/…`: es un archivo de tu disco, y solo existe para ti. Si le mandas ese enlace a alguien, en su computador no hay nada.

Publicar es copiar esa carpeta a un computador que está siempre encendido, conectado a internet, y que entrega los archivos a quien los pida. Para una página como la de Rocío, eso se consigue gratis, en una tarde, y sin saber administrar servidores.

> **Imagínalo así.** Imagina dos negocios de la misma calle. Uno es un restaurante: cada cliente pide algo distinto y la cocina prepara cada plato en el momento. El otro es un exhibidor de folletos en la entrada de un museo: los folletos ya están impresos, todos iguales, y quien llega toma uno. El restaurante necesita cocineros; el exhibidor solo necesita que alguien lo llene de vez en cuando. Una página estática es el exhibidor de folletos.

La carpeta de este capítulo es `cap10_publicar/`. Respecto de `cap09_formularios/`, agrega una página `404.html`, un `README.md` con los pasos para publicar y un archivo opcional, `revisar.py`, para revisar el sitio antes de subirlo.

## Qué es un sitio estático y qué es un servidor de archivos

Un **sitio estático** (*static site*) es un sitio cuyos archivos ya están listos antes de que alguien los pida: el servidor los entrega tal como están, iguales para todas las personas. La página de Rocío es estática: `index.html` dice lo mismo para ti, para mí y para su próximo cliente. Un **sitio dinámico** (*dynamic site*), en cambio, arma cada página en el momento, con un programa que corre en el servidor: una tienda que muestra tu carrito, un banco que muestra tu saldo.

El computador que entrega los archivos de un sitio estático se llama **servidor de archivos** (*file server*) o, más en general, **servidor web** (*web server*). Su trabajo es casi mecánico. Recibe una petición por una dirección, busca el archivo que corresponde y lo devuelve. La regla para encontrarlo es la misma que usaste con las rutas relativas desde el [capítulo 2](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html): la ruta del URL es la ruta dentro de la carpeta.

| Lo que pide el navegador | Lo que entrega el servidor |
|---|---|
| `https://rocio-andrade-ejemplo.github.io/` | `index.html` de la raíz |
| `…github.io/proyectos.html` | `proyectos.html` |
| `…github.io/css/estilos.css` | `estilos.css` de la carpeta `css` |
| `…github.io/no-existe.html` | `404.html`, con el código 404 |

Dos detalles de esa tabla. Cuando la ruta termina en `/`, el servidor entrega el `index.html` de esa carpeta: por eso la página de inicio se llama así. (Esa regla es del servidor: en tu disco, con doble clic, una ruta que termina en `/` muestra el listado de la carpeta. Por eso los enlaces de Rocío a Inicio dicen `index.html` y funcionan en los dos lados.) Y cuando no encuentra el archivo, responde con el código **404** (*Not Found*, no encontrado) y, si existe, con una página `404.html`. La de Rocío dice «Esta página no existe» y ofrece un enlace al inicio, en lugar de dejar a la persona frente a un mensaje en inglés.

Mira las rutas de `404.html`: empiezan con `/`, como `/css/estilos.css`. Las demás páginas de Rocío usan rutas relativas (`css/estilos.css`), pero esta no puede, porque el servidor la entrega en **cualquier** dirección que no existe. Si alguien pide `…github.io/proyectos/2023/viejo.html`, una ruta relativa buscaría los estilos en `proyectos/2023/css/`, que no existe. La barra inicial dice «desde la raíz del sitio», y funciona desde cualquier lugar. El precio: si abres `404.html` con doble clic, se ve sin estilo, porque en tu disco la raíz es `C:\` o `/`. Publicada, se ve bien.

¿Por qué esto importa para publicar gratis? Porque entregar archivos es barato. No hay programa que correr ni base de datos que cuidar, y el mismo archivo se puede copiar a servidores de todo el mundo para que llegue rápido. Por eso varias empresas lo regalan para sitios pequeños: GitHub Pages, Netlify, Cloudflare Pages y otros. La contracara la viste en el capítulo anterior: un sitio estático no puede recibir un formulario por sí mismo, y por eso el de Rocío envía a un servicio externo. (Cómo encuentra el navegador al servidor, con DNS e IP, está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).)

*Diagrama: **El exhibidor y la cocina.** Dos franjas. Arriba, el sitio estático de Rocío: tres personas piden `https://rocio-andrade-ejemplo.github.io/`, y el servidor de archivos les entrega a las tres el mismo `index.html`, sacado de una carpeta con `index.html`, `proyectos.html`, `contacto.html`, `404.html`, `css/` e `img/`. Abajo, un sitio dinámico: tres personas piden «mi carrito», y un programa en el servidor consulta una base de datos y arma una página distinta para cada una. A la derecha, lo que cuesta cada uno: arriba «copiar archivos: gratis para sitios pequeños»; abajo «un programa siempre encendido y una base de datos».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-1))

## Lo mínimo de Git para publicar, con los comandos de cada sistema operativo (Git a fondo está en DevOps)

Para que GitHub publique tu página, primero tus archivos tienen que estar en GitHub. Hay dos caminos: subirlos con el navegador (lo verás al final de esta sección) o con Git. Vale la pena conocer Git, porque es lo que usan casi todos los sitios del mundo para guardar su código, y porque después cada cambio se publica con tres comandos.

**Git** es un programa de **control de versiones** (*version control*): guarda fotos sucesivas de una carpeta, cada una con una nota que dice qué cambió. Si un día rompes algo, vuelves a la foto anterior. La carpeta que Git vigila se llama **repositorio** (*repository*, o *repo*), y cada foto, un **commit** (confirmación). **GitHub** es otra cosa: un sitio web que guarda copias de repositorios en internet, y que además puede publicarlos como página web. Git es el programa; GitHub, el lugar.

> **Imagínalo así.** Piensa en un álbum de fotos de una obra en construcción. Antes de cada foto, eliges qué entra en el cuadro (preparar); después tomas la foto y le escribes una nota al reverso (confirmar). El álbum vive en tu casa. Cuando quieres que otros lo vean, llevas una copia a una galería (enviar). Git es la cámara y el álbum; GitHub, la galería.

Para publicar te bastan cinco comandos:

- `git init` convierte la carpeta en un repositorio (crea una carpeta oculta `.git` donde guarda las fotos).
- `git add` elige qué archivos entran en la próxima foto. Con un punto, `git add .`, entran todos los de la carpeta.
- `git commit` toma la foto, con una nota entre comillas.
- `git remote add` le dice a Git la dirección del repositorio en GitHub, con un apodo, que por costumbre es `origin`.
- `git push` envía las fotos nuevas a GitHub.

Hay mucho más (ramas, fusiones, volver atrás, trabajar en equipo), y está en el curso [«DevOps»](https://aaramirez.github.io/devops/temario.html). Para tu página, esto alcanza.

*Diagrama: **Tres lugares y tres comandos.** Cuatro columnas de izquierda a derecha: tu carpeta (los archivos que editas), el área de preparación, el historial local (la carpeta `.git`) y el repositorio en GitHub. Flechas entre ellas: `git add .` lleva los archivos de la carpeta al área de preparación; `git commit -m "Primera versión de mi página"` los guarda como una foto en el historial; `git push` copia las fotos nuevas a GitHub. Las tres primeras columnas están en una franja «en tu computador»; la cuarta, en una franja «en internet». Encima, una sola vez al principio: `git init` y `git remote add origin`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-2))

**Antes de empezar**, necesitas tres cosas:

1. **Git instalado.** En Windows, descarga el instalador de Git para Windows desde git-scm.com (trae Git Bash y el administrador de credenciales). En macOS, el comando `xcode-select --install` instala las herramientas de Apple, que incluyen Git. En Linux, viene en el gestor de paquetes. Para comprobarlo, `git --version` debe responder con un número de versión; para `git init -b main` necesitas la 2.28 o más nueva.
2. **Una cuenta gratuita en GitHub**, en github.com. Elige bien el usuario: va a ser parte de tu dirección.
3. **Tu carpeta**, en un lugar fijo. Copia `cap10_publicar` a tus Documentos con el nombre `mi-pagina` y cambia los datos de Rocío por los tuyos.

```
# Windows
winget install --id Git.Git -e --source winget

# macOS
xcode-select --install

# Linux (Debian y Ubuntu)
# Linux (Fedora)
sudo apt install git
sudo dnf install git
```

(En Windows, si no tienes `winget`, usa el instalador de git-scm.com.) Después, solo la primera vez en ese computador, dile a Git quién eres. El nombre y el correo quedan escritos en cada commit, y GitHub los muestra en tu repositorio público:

```
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

Ahora sí, los cinco comandos. Abre la terminal (en Windows, PowerShell o Git Bash; en macOS y Linux, Terminal), entra en tu carpeta y ejecútalos uno a uno. Cambia `TU-USUARIO` por tu usuario de GitHub; para Rocío sería `rocio-andrade-ejemplo`. El último lo dejas para después de crear el repositorio en GitHub, en la sección siguiente.

```
# Windows (PowerShell)
cd "$HOME\Documents\mi-pagina"
git init -b main
git add .
git commit -m "Primera versión de mi página"
git remote add origin https://github.com/TU-USUARIO/TU-USUARIO.github.io.git
git push -u origin main

# macOS y Linux
cd ~/Documents/mi-pagina
git init -b main
git add .
git commit -m "Primera versión de mi página"
git remote add origin https://github.com/TU-USUARIO/TU-USUARIO.github.io.git
git push -u origin main
```

El `-b main` de `git init` le pone a la rama principal el nombre `main`, el mismo que espera GitHub. El `-u` de `git push` deja recordado adónde enviar: la próxima vez basta `git push`.

Así respondió Git en esta máquina, con Git 2.53 en Windows, sobre una copia de `cap10_publicar` en una carpeta de prueba. Para no publicar nada, el `push` fue a un repositorio de prueba en el mismo disco (`../remoto-de-prueba.git`) en lugar de GitHub. Con GitHub, la línea `To` muestra la dirección de tu repositorio y antes aparecen unas líneas que cuentan el avance del envío:

```
[main (root-commit) 27a740b] Primera versión de mi página
 18 files changed, 740 insertions(+)
 create mode 100644 404.html
 create mode 100644 README.md
 create mode 100644 contacto.html
 create mode 100644 css/estilos.css
 …
 create mode 100644 proyectos.html
 create mode 100644 revisar.py
To ../remoto-de-prueba.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

En Windows, `git add` puede avisar `LF will be replaced by CRLF` por cada archivo. Es un aviso sobre la forma de marcar el fin de línea en Windows y en los demás sistemas; no es un error, y la página funciona igual. El número `27a740b` es el identificador de la foto: el tuyo será otro.

La primera vez que hagas `git push` a GitHub, Git te pedirá entrar a tu cuenta. GitHub ya no acepta tu contraseña en la terminal. En Windows, Git para Windows trae el administrador de credenciales (*Git Credential Manager*), que abre una ventana del navegador para que entres. En macOS y Linux, lo más sencillo es GitHub CLI: instalas el programa `gh` y corres `gh auth login`, que también abre el navegador. Es un paso de una sola vez.

Desde ahí, cada cambio se publica con tres comandos: `git add .`, `git commit -m "Qué cambiaste"` y `git push`. En la prueba, después de cambiar una frase de `index.html`, Git respondió `1 file changed, 1 insertion(+), 1 deletion(-)`: solo viaja lo que cambió.

**Sin Git.** Si prefieres no usar la terminal, GitHub deja subir archivos con el navegador: en la página del repositorio, el botón «Add file» tiene la opción «Upload files», donde arrastras los archivos (también carpetas) y confirmas con una nota. GitHub hace el commit por ti. Admite hasta 100 archivos a la vez y 25 MiB por archivo, de sobra para una página personal. Cada cambio posterior es volver a subir el archivo que cambiaste.

## GitHub Pages paso a paso (un sitio con plantillas y muchas páginas está en Jekyll y GitHub Pages)

**GitHub Pages** es el servicio de GitHub que publica como sitio web los archivos de un repositorio. Es gratuito y entrega todo por HTTPS. Hay dos clases de sitio: el **sitio de usuario** (*user site*), uno por cuenta, que vive en `https://TU-USUARIO.github.io/`, y los **sitios de proyecto** (*project sites*), uno por repositorio, que viven en una subcarpeta: `https://TU-USUARIO.github.io/nombre-del-repositorio/`. Para tu página personal, el de usuario: la dirección es más corta y la `404.html`, con sus rutas desde la raíz, funciona tal cual.

Estos son los pasos, según la documentación actual de GitHub:

1. **Crea el repositorio.** En github.com, con tu sesión abierta, el botón «New» (o el «+» de arriba a la derecha y «New repository»). El nombre tiene que ser exactamente `TU-USUARIO.github.io`, todo en minúsculas aunque tu usuario tenga mayúsculas: el de Rocío sería `rocio-andrade-ejemplo.github.io`. Elige **Public**: con una cuenta gratuita, GitHub Pages solo publica repositorios públicos. Deja sin marcar las opciones de agregar README, `.gitignore` o licencia, para que el repositorio nazca vacío. «Create repository».
2. **Sube los archivos.** Con los comandos de la sección anterior (ahora sí, el `git remote add` y el `git push`) o con «Upload files». `index.html` tiene que quedar en la raíz del repositorio, no dentro de otra carpeta.
3. **Activa Pages.** En el repositorio: «Settings», y en la barra lateral, dentro de «Code, planning, and automation», «Pages». En «Build and deployment», elige en «Source» la opción «Deploy from a branch». En la lista de ramas, elige `main`, deja la carpeta en `/ (root)` y pulsa «Save».
4. **Espera.** GitHub dice que un cambio puede tardar hasta 10 minutos en publicarse. En la misma página de Pages aparece la dirección cuando está lista; también la pestaña «Actions» del repositorio muestra el avance.
5. **Abre tu dirección**: `https://TU-USUARIO.github.io/`. Prueba también una dirección que no existe, para ver tu `404.html`.

*Diagrama: **De la carpeta a la dirección pública.** Cinco participantes con sus líneas de vida: tu computador, el repositorio `rocio-andrade-ejemplo.github.io` en GitHub, GitHub Pages, los servidores que entregan el sitio y el navegador de una persona cualquiera. ① `git push` (o «Upload files»): los archivos llegan al repositorio, en la rama `main`. ② GitHub Pages ve el cambio y copia la rama a sus servidores; una barra a la derecha dice «hasta 10 minutos». ③ La persona escribe `https://rocio-andrade-ejemplo.github.io/`. ④ Los servidores responden por HTTPS con `index.html` y después con el CSS y las imágenes. ⑤ Una petición a una dirección que no existe recibe `404.html` con el código 404.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-3))

Algunas cosas que conviene saber de GitHub Pages:

- **Jekyll pasa primero.** Cuando publicas desde una rama, GitHub procesa los archivos con Jekyll, un generador de sitios. Con HTML puro como el de Rocío no cambia nada: los copia tal cual. (Si un día quieres plantillas para muchas páginas, Jekyll es el tema del curso [«Sitios con Jekyll y GitHub Pages»](https://aaramirez.github.io/jekyll/temario.html).)
- **Tiene límites, generosos para una página personal.** El sitio publicado no puede pasar de 1 GB, y GitHub fija un límite flexible de 100 GB de transferencia al mes. Los archivos de la página de Rocío suman unos 95 KB (medido en `cap10_publicar/`, sin el README ni `revisar.py`).
- **No es para todo.** Las condiciones de GitHub Pages dicen que no es un alojamiento gratuito para una tienda en línea ni para un negocio que cobre por internet, y que no se debe usar para enviar contraseñas o números de tarjeta. Una página personal, un portafolio o la página de un proyecto son justo su uso.
- **Todo es público.** El repositorio también: cualquiera puede leer tus archivos. Nunca subas nada privado a la carpeta del sitio.

> **Laboratorio interactivo: El viaje de un archivo: de tu carpeta a la dirección pública**
>
> Elige cómo publicas (Git, subir en el navegador o Netlify Drop) y avanza paso a paso: en cada etapa ves dónde están los archivos de la página de Rocío y qué comando o botón los movió. Al final, un navegador simulado muestra lo que recibe la persona que escribe la dirección. Elige después un error común (la carpeta de afuera, `Index.html` con mayúscula, otro nombre de repositorio, un repositorio privado, un sitio sin reclamar) y mira en qué paso aparece y qué ve la persona.
>
> Simulado: los nombres, los pasos y los tiempos salen de la documentación de GitHub Pages y de Netlify; tu red y el momento del día cambian lo que tarda de verdad.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/10-publicar.html#10-lab-1

## Netlify: arrastrar y soltar una carpeta

**Netlify** es otro servicio que publica sitios estáticos, con un plan gratuito. Su forma más directa se llama **Netlify Drop**: abres `https://app.netlify.com/drop` y arrastras la carpeta del sitio a la zona marcada. En unos segundos tienes una dirección que termina en `.netlify.app`, con un nombre elegido al azar (después lo puedes cambiar), y servida por HTTPS.

¿Hace falta una cuenta? Aquí la documentación de Netlify es precisa, y conviene leerla con cuidado:

- **Para soltar la carpeta, no.** La propia documentación dice que Drop funciona «sin cuenta».
- **Pero sin cuenta, el sitio no es público.** Si sueltas la carpeta sin haber entrado, la dirección queda protegida con una clave temporal hasta que **reclamas** el sitio, entrando a tu cuenta o creando una gratuita.
- **Y sin reclamarlo, caduca.** Un sitio que nadie reclama expira solo. La documentación no da un plazo fijo; el blog de Netlify cuenta que en enero de 2022 la ventana para reclamar pasó de 24 horas a una hora, y que desde 2025 los sitios sin reclamar se suspenden y se borran una semana después.

En resumen: Netlify Drop es la forma más rápida de **ver** tu sitio en internet, y para **dejarlo** publicado necesitas, igual que en GitHub, una cuenta gratuita. Con la sesión abierta, sueltas la carpeta y el sitio queda en tu cuenta, sin clave temporal. (Las cuentas nuevas pueden tener activada la opción de proyectos privados por defecto; en ese caso, lo haces público desde la configuración del sitio.)

Tres detalles prácticos. Suelta la carpeta cuyo nivel superior tiene `index.html`, no la carpeta que la contiene: si no, el sitio responde «Page not found» en la raíz. Netlify también usa tu `404.html` sin configurar nada: su documentación dice que si el sitio tiene una página `404.html`, la muestra sola para cualquier dirección que no exista. Y para publicar un cambio, desde el panel del sitio vuelves a soltar la carpeta actualizada: reemplaza a la anterior, en la misma dirección.

*Diagrama: **GitHub Pages o Netlify Drop.** Una tabla de siete filas y dos columnas. Filas: cuenta (GitHub: cuenta gratuita desde el principio; Netlify: se puede soltar sin cuenta, pero queda con clave y caduca si no se reclama con una cuenta gratuita), cómo se suben los archivos (Git o «Upload files» / arrastrar la carpeta), la dirección (`TU-USUARIO.github.io` / un nombre al azar `.netlify.app`, que se puede cambiar), cuánto tarda (hasta 10 minutos / segundos), cómo se publica un cambio (`git push` / volver a soltar la carpeta), página 404 (`404.html` en la raíz, en los dos) y HTTPS (automático en los dos). Al pie: «los dos sirven los mismos archivos; tu carpeta no cambia».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-4))

## Un dominio propio y HTTPS

`rocio-andrade-ejemplo.github.io` funciona, pero es largo y lleva el nombre de GitHub. Muchas personas prefieren una dirección propia, como `rocioandrade.example` (en el curso usamos `.example`, una terminación reservada para ejemplos que no se puede comprar). Un **dominio** (*domain*) se alquila por año a un **registrador** (*registrar*), una empresa autorizada para venderlos; esa es la única parte de este capítulo que cuesta dinero. GitHub Pages y Netlify no cobran por usar tu dominio con ellos.

Conectar el dominio son dos pasos: decirle al servicio cuál es tu dominio, y decirle al mundo, en el **DNS** (*Domain Name System*, sistema de nombres de dominio), que ese dominio apunta al servicio. El DNS es la guía telefónica de internet; cómo funciona por dentro está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html). Aquí solo hace falta saber que en el panel de tu registrador se agregan **registros** (*records*), cada uno con un tipo y un valor. Con GitHub Pages, según su documentación:

| Para | Tipo de registro | Valor |
|---|---|---|
| `rocioandrade.example` (el dominio «desnudo», o *apex*) | `A` | cuatro registros: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y `185.199.111.153` |
| `www.rocioandrade.example` | `CNAME` | `rocio-andrade-ejemplo.github.io` |

Un registro `A` dice «este nombre está en esta dirección IP»; un `CNAME` dice «este nombre es un alias de este otro nombre». GitHub publica también cuatro direcciones IPv6 para registros `AAAA`, opcionales. Después, en «Settings → Pages», escribes tu dominio en «Custom domain» y pulsas «Save». Cuando publicas desde una rama, GitHub agrega a la raíz del repositorio un archivo llamado `CNAME`, sin extensión, con tu dominio adentro: es la nota con la que GitHub recuerda qué dominio sirve ese repositorio. Como ese archivo lo agrega GitHub, la próxima vez que vayas a publicar desde tu computador, trae primero ese cambio con `git pull`; si no, `git push` lo rechaza.

Dos advertencias de la documentación. Los cambios del DNS pueden tardar hasta 24 horas en verse en todo el mundo, así que no te asustes si al principio no funciona. Y GitHub recomienda **verificar** el dominio en la configuración de tu cuenta antes de conectarlo, para que nadie más pueda usarlo con su propio repositorio.

¿Y el candado? **HTTPS** (*HTTP Secure*, HTTP seguro) cifra lo que viaja entre el navegador y el servidor: nadie en el camino puede leer ni cambiar la página, ni los datos de un formulario. Para eso, el servidor necesita un **certificado** (*TLS certificate*) que pruebe que es dueño del dominio. Los dos servicios lo resuelven solos y gratis:

- En GitHub Pages, los sitios en `github.io` van por HTTPS automáticamente. Con un dominio propio bien configurado, GitHub pide el certificado a Let's Encrypt, una autoridad de certificación gratuita, y lo renueva sin que hagas nada. Marca la casilla «Enforce HTTPS» para que quien escriba `http://` sea enviado a `https://`.
- En Netlify, la dirección `.netlify.app` tiene HTTPS desde el primer momento, y con un dominio propio Netlify pide y renueva un certificado de Let's Encrypt automáticamente.

*Diagrama: **Un dominio propio, pieza por pieza.** Tres franjas. A la izquierda, «tu registrador»: el panel del DNS de `rocioandrade.example` con cuatro registros `A` hacia `185.199.108.153` a `185.199.111.153` y un `CNAME` de `www` hacia `rocio-andrade-ejemplo.github.io`. Al centro, «GitHub»: el repositorio con su archivo `CNAME` (una línea: `rocioandrade.example`) y la configuración de Pages con «Custom domain» y «Enforce HTTPS» marcada. A la derecha, «Let's Encrypt», que entrega el certificado a GitHub. Abajo, el navegador escribe `rocioandrade.example`: pregunta al DNS (①), recibe una de las cuatro IP (②), pide la página a GitHub por HTTPS con el certificado (③) y recibe `index.html` (④). Una nota: «el DNS puede tardar hasta 24 horas».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-5))

## Revisar antes de publicar: enlaces rotos, peso y accesibilidad

Publicar es fácil; publicar algo roto, también. Antes de cada `git push` conviene una revisión de cinco minutos:

1. **Enlaces e imágenes.** Abre cada página con doble clic y haz clic en cada enlace. En la Consola, un archivo que no carga aparece en rojo (`net::ERR_FILE_NOT_FOUND`), como en el [capítulo 2](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html). Revisa también las mayúsculas: en tu computador `Foto.jpg` y `foto.jpg` pueden ser el mismo archivo, en el servidor no.
2. **Peso.** En la pestaña Red, con la casilla «Inhabilitar caché» (*Disable cache*) marcada, recarga y mira el total transferido abajo. Una imagen de varios megabytes es la causa más común de una página lenta; el [capítulo 5](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html) explica cómo achicarla.
3. **HTML válido.** El validador del W3C, en `validator.w3.org`, revisa el HTML gratis y sin registro. En «Validate by File Upload» subes un archivo; en «Validate by URI», la dirección ya publicada.
4. **Accesibilidad.** Lighthouse, en las herramientas del navegador, con la categoría Accesibilidad, como en el [capítulo 8](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html). Y la prueba que ninguna herramienta reemplaza: recorrer la página con el teclado.
5. **Lo personal.** ¿Cambiaste todos los datos de Rocío por los tuyos? ¿Hay algo en la carpeta que no quieres que sea público?

Si tienes Python instalado, la carpeta trae un ayudante **opcional**, `revisar.py`, que hace los pasos 1 y 2 de una vez en todas las páginas. Usa solo lo que trae Python (no instala nada) y no cambia ningún archivo: avisa de enlaces e imágenes que apuntan a un archivo que no existe, de imágenes sin `alt` y de imágenes de más de 200 KB. Si no tienes Python, sáltalo sin culpa: la lista de arriba revisa lo mismo con el navegador.

```
# Windows
python revisar.py

# macOS y Linux
python3 revisar.py
```

Así respondió en esta máquina sobre `cap10_publicar/`:

```
index.html
  peso de la página con todo lo que carga: 78,3 KB (cuenta cada formato de imagen, aunque el navegador baje uno solo)
…
4 páginas revisadas: 0 errores, 0 avisos.
```

Y así, sobre una copia con dos errores puestos a propósito (una ruta mal escrita y una imagen sin `alt`):

```
index.html
  ERROR  enlace roto: <img src="img/rocio400.jpg">
  ERROR  imagen sin alt (línea 95): img/cuentos-del-rio-600.jpg
```

Cuando termina con errores, `revisar.py` sale con un código distinto de cero, la forma estándar en que un programa avisa «algo falló». Eso permite usarlo más adelante en una revisión automática, algo que se ve en «DevOps».

### Práctica (en el navegador): Lighthouse completo sobre el sitio publicado

Vas a auditar tu sitio ya publicado con Lighthouse, en sus cuatro categorías. Si todavía no lo publicaste, usa cualquier página de este curso, que también es un sitio estático en GitHub Pages.

1. Abre tu dirección pública (por ejemplo `https://TU-USUARIO.github.io/`) en Chrome, en una ventana de incógnito, para que las extensiones no cambien el resultado.
2. Abre las herramientas (F12) y ve a la pestaña Lighthouse. Deja marcadas las cuatro categorías: Rendimiento (*Performance*), Accesibilidad (*Accessibility*), Prácticas recomendadas (*Best practices*) y SEO. Elige el dispositivo «Móvil» y pulsa «Analizar la carga de la página».
3. Anota las cuatro notas. Abre los hallazgos de cada categoría y lee los dos primeros.
4. Repite con «Computadora» y compara la nota de Rendimiento.

**Qué observar:** una página estática pequeña, con imágenes livianas y sin JavaScript, suele sacar notas altas en Rendimiento, porque no hay nada que esperar; las imágenes con `width` y `height` evitan que la página salte mientras carga. Si Accesibilidad perdió puntos, el hallazgo te dice qué elemento lo causó. En SEO, es probable que Lighthouse avise que falta la `meta description`: es lo primero que agrega el capítulo siguiente. La nota de Rendimiento cambia de una corrida a otra y entre «Móvil» y «Computadora», porque Lighthouse simula una conexión y un procesador más lentos para el móvil; qué mide exactamente (las Core Web Vitals) está en el capítulo de [rendimiento de «Frontend»](https://aaramirez.github.io/frontend/10-rendimiento.html).

### Práctica (en la terminal): Los encabezados de la respuesta en la dirección pública

Vas a pedir solo los encabezados de una página publicada en GitHub Pages, primero con `https` y después con `http`, y a compararlos con lo que muestra la pestaña Red. Usa tu dirección; si todavía no publicaste, usa la de este curso, como en el ejemplo.

```
# Windows (PowerShell)
curl.exe -I https://aaramirez.github.io/paginas-web/
curl.exe -I http://aaramirez.github.io/paginas-web/
curl.exe -I https://aaramirez.github.io/paginas-web/no-existe.html

# macOS y Linux
curl -I https://aaramirez.github.io/paginas-web/
curl -I http://aaramirez.github.io/paginas-web/
curl -I https://aaramirez.github.io/paginas-web/no-existe.html
```

1. En la primera respuesta, busca el código de estado (la primera línea), `Server`, `Content-Type`, `Cache-Control` y `Last-Modified`.
2. En la segunda, busca el código y `Location`.
3. En la tercera, solo el código.
4. Ahora abre la misma dirección en Chrome con la pestaña Red abierta, haz clic en el documento y compara sus encabezados de respuesta con los de `curl`. Mira también la columna «Protocolo» (*Protocol*): si no la ves, haz clic derecho en los títulos de las columnas y actívala.

**Qué observar:** en esta máquina, la primera respuesta empezó con `HTTP/1.1 200 OK` y trajo `Server: GitHub.com`, `Content-Type: text/html; charset=utf-8` y `Cache-Control: max-age=600`: el navegador puede guardar la página 600 segundos (10 minutos) sin volver a pedirla, una razón más por la que un cambio tarda un poco en verse. La segunda respondió `HTTP/1.1 301 Moved Permanently` con `Location: https://aaramirez.github.io/paginas-web/`: GitHub manda a HTTPS a quien llega por `http://`. La tercera, `HTTP/1.1 404 Not Found`. En Chrome, el protocolo suele decir `h2` o `h3` (versiones más nuevas de HTTP que `curl` no siempre usa) y aparecen encabezados que `curl -I` no muestra igual. Las fechas, los identificadores y los nombres de los servidores intermedios cambian en cada consulta. Qué significa cada encabezado, a fondo, está en [HTTP a fondo](https://aaramirez.github.io/backend/02-http-a-fondo.html).

## Dar de alta el sitio en los buscadores: lo ve el capítulo siguiente

Tu página ya tiene dirección, pero eso no significa que Google la conozca. Los buscadores descubren páginas siguiendo enlaces desde otras páginas que ya conocen, y una página recién publicada, que nadie enlaza, puede tardar en aparecer. Hay una forma de avisarles directamente, con Google Search Console, y unas etiquetas en el `head` que deciden cómo se ve tu página en un resultado de búsqueda y cuando alguien la comparte en un chat. Todo eso es el [capítulo 11](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html), y por eso lo dejamos para después de publicar: casi todas sus herramientas necesitan una dirección pública para probar.

> **En la práctica.** El curso que estás leyendo es un sitio estático publicado en GitHub Pages, con el mismo mecanismo de este capítulo. Un programa arma los archivos HTML de cada capítulo en una carpeta, la carpeta es un repositorio de Git, y cada publicación es un `git push` a un repositorio con GitHub Pages activado. Lo comprobaste en la práctica: `Server: GitHub.com`. Los equipos que publican documentación, blogs técnicos o la página de un proyecto de código abierto trabajan así a diario, con GitHub Pages, Netlify, Cloudflare Pages u otros servicios parecidos. Cuando el sitio crece, lo que cambia es cómo se generan los archivos (con plantillas, como Jekyll), no cómo se publican.

## Lo que te llevas

**Publicar pronto y seguido: un sitio estático no necesita servidor propio.** Una página estática son archivos listos que un servidor de archivos entrega tal cual: la ruta del URL es la ruta en la carpeta, `index.html` es la página de cada carpeta y `404.html` responde cuando algo no existe, con rutas desde la raíz. Con Git, cinco comandos suben la carpeta a GitHub la primera vez (`git init`, `git add`, `git commit`, `git remote add`, `git push`) y tres publican cada cambio. GitHub Pages publica gratis un repositorio público llamado `TU-USUARIO.github.io` desde la rama `main`, en hasta 10 minutos y con HTTPS. Netlify Drop publica en segundos arrastrando la carpeta; sin cuenta el sitio queda con clave y caduca, así que para dejarlo hace falta reclamarlo con una cuenta gratuita. Un dominio propio es lo único que cuesta: se conecta con registros `A` y `CNAME` en el DNS, y el certificado de HTTPS llega solo. Y antes de cada publicación, cinco minutos de revisión: enlaces, peso, HTML válido, accesibilidad y datos personales. En el capítulo siguiente, que Google encuentre tu página y que se vea bien cuando alguien la comparte.

## Pruébate

### Pruébate

- **¿Por qué una página como la de Rocío se puede publicar gratis y una tienda en línea no?**
  Respuesta: Porque es estática: el servidor solo entrega archivos que ya existen, iguales para todos, y eso es barato. Una tienda necesita un programa que corra en el servidor y una base de datos, y las condiciones de GitHub Pages además excluyen las tiendas y los negocios que cobran en línea.
- **¿Qué archivo entrega el servidor cuando alguien escribe `https://rocio-andrade-ejemplo.github.io/` sin nada más?**
  Respuesta: El `index.html` de la raíz del repositorio. Si no existe, responde con un 404.
- **¿Por qué `404.html` usa `/css/estilos.css` y no `css/estilos.css`, y qué pasa si la abres con doble clic?**
  Respuesta: Porque el servidor la entrega en cualquier dirección que no existe, también dentro de carpetas, y una ruta relativa buscaría los estilos en el lugar equivocado; la barra inicial la hace partir de la raíz del sitio. Con doble clic, la raíz es la del disco, así que se ve sin estilo.
- **¿Qué hace cada uno de estos comandos: `git add .`, `git commit -m "…"` y `git push`?**
  Respuesta: `git add .` prepara todos los archivos de la carpeta para la próxima foto; `git commit` guarda la foto con su nota en el historial de tu computador; `git push` envía las fotos nuevas al repositorio en GitHub.
- **Creaste un repositorio llamado `mi-pagina` y activaste Pages. ¿En qué dirección queda el sitio?**
  Respuesta: En `https://TU-USUARIO.github.io/mi-pagina/`, porque es un sitio de proyecto. Para la dirección corta, el repositorio tiene que llamarse `TU-USUARIO.github.io`.
- **Soltaste tu carpeta en Netlify Drop sin entrar a ninguna cuenta. ¿Tu sitio ya es público y para siempre?**
  Respuesta: No. Queda protegido con una clave temporal hasta que lo reclamas con una cuenta (puede ser gratuita), y si nadie lo reclama, caduca.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre los registros DNS `A`, `AAAA`, `CNAME` y `ALIAS`, y por qué muchos registradores no dejan poner un `CNAME` en el dominio desnudo?
   Pista: busca «CNAME at apex».
2. ¿Qué es una CDN (*Content Delivery Network*) y por qué los servicios de sitios estáticos copian los archivos a servidores de varios países?
   Pista: busca «qué es una CDN».
3. ¿Qué es Let's Encrypt, quién lo creó y por qué sus certificados duran solo unos meses?
   Pista: busca la sección «How It Works» del sitio de Let's Encrypt.
4. ¿Qué es una toma de control de subdominio (*subdomain takeover*) y por qué GitHub recomienda verificar el dominio antes de conectarlo?
   Pista: busca «verifying your custom domain GitHub Pages».
5. ¿Qué es el archivo `.nojekyll` y en qué casos un sitio de HTML puro lo necesita en GitHub Pages?
   Pista: busca qué hace Jekyll con las carpetas que empiezan con guion bajo.
6. ¿Qué es un generador de sitios estáticos (Jekyll, Hugo, Eleventy, Astro) y qué problema resuelve cuando un sitio tiene cientos de páginas?

## Para saber más

### Para saber más

- [Inicio rápido para GitHub Pages](https://docs.github.com/es/pages/quickstart) · la guía oficial para publicar tu primer sitio, en español
- [Administrar un dominio personalizado para tu sitio de GitHub Pages](https://docs.github.com/es/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) · los registros DNS, el archivo CNAME y la verificación, en español
- [Proteger tu sitio de GitHub Pages con HTTPS](https://docs.github.com/es/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) · cuándo es automático y qué hace «Enforce HTTPS», en español
- [Get started with Drop](https://docs.netlify.com/start/get-started-with-drop/) · la documentación de Netlify Drop: sin cuenta, la clave temporal y cómo reclamar el sitio, en inglés
- [Thirteen years of Netlify Drop](https://www.netlify.com/blog/thirteen-years-of-netlify-drop/) · la historia de Drop y de cómo cambió la ventana para reclamar un sitio, en inglés
- [Instalar Git](https://git-scm.com/downloads) · los instaladores oficiales para Windows, macOS y Linux

---

# Que Google te encuentre y se vea bien al compartir

*Tu página ya está publicada, pero nadie la busca por su dirección: la gente escribe «ilustradora en Medellín» en Google o recibe el enlace en un chat. Este capítulo explica cómo un buscador encuentra, guarda y ordena las páginas, y qué etiquetas del head deciden cómo se ve la tuya en el resultado de búsqueda y en la tarjeta que aparece al compartirla. Todo se ve en la página de Rocío, que en este capítulo queda terminada. Sin trucos: lo que más pesa sigue siendo escribir algo útil para las personas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html.

## Cómo funciona un buscador: rastrear, indexar y ordenar

En el capítulo anterior publicaste tu página. Ya tiene una dirección, como `https://rocio-andrade-ejemplo.github.io/`, pero casi nadie escribe una dirección completa. Quien busca una ilustradora escribe «ilustradora libros infantiles Medellín» en un **buscador** (*search engine*), y quien recibe tu enlace en un chat ve primero una tarjeta con una imagen y un título. Este capítulo trata de esos dos momentos. Trabajas sobre `cap11_buscadores_y_redes/`, el sitio terminado: compárala con `cap10_publicar/` y verás que casi todo lo nuevo está en el `head`.

> **Imagínalo así.** Un buscador funciona como una biblioteca enorme con un bibliotecario incansable. Primero sale a recorrer la ciudad y trae una copia de cada folleto que encuentra (rastrear). Después lee cada folleto, anota de qué trata y lo guarda en un fichero (indexar). Cuando alguien llega con una pregunta, busca en el fichero y le entrega primero los folletos que mejor la responden (ordenar). El bibliotecario no lee tu folleto mientras la persona espera: lo leyó antes.

Google describe su buscador en tres etapas, y no todas las páginas pasan por las tres:

1. **Rastrear** (*crawling*). Un programa llamado **rastreador** (*crawler*), que en Google se llama **Googlebot**, descarga páginas. Descubre direcciones nuevas siguiendo enlaces desde páginas que ya conoce y leyendo los mapas del sitio. Googlebot también ejecuta el JavaScript de la página con una versión reciente de Chrome, para ver lo que aparece después de cargar.
2. **Indexar** (*indexing*). Google analiza el texto, las imágenes y algunas etiquetas, y guarda lo que entendió en su **índice** (*index*), la gran base de datos de páginas. Si encuentra varias páginas casi iguales, elige una como la principal. Indexar no está garantizado: Google procesa muchas páginas que no guarda.
3. **Mostrar resultados** (*serving*). Cuando alguien busca, Google toma del índice las páginas que responden y las **ordena** (*ranking*) por relevancia y calidad, teniendo en cuenta cosas como el idioma, el lugar y el dispositivo de quien busca.

Google aclara que no cobra por rastrear más seguido ni por subir a nadie en los resultados; los anuncios van aparte y marcados. Lo que sí puedes hacer es ayudarle en cada etapa: que llegue a tus páginas, que entienda de qué tratan y que tenga razones para mostrarlas. A ese trabajo se le llama **SEO** (*Search Engine Optimization*, optimización para buscadores). Bing funciona con las mismas etapas; aquí se usa Google porque publica más documentación.

*Diagrama: **Rastrear, indexar y ordenar.** Cuatro participantes de izquierda a derecha: el sitio de Rocío, Googlebot, el índice de Google y la persona que busca. El tiempo corre hacia abajo. ① Googlebot pide `robots.txt` y lee qué puede visitar y dónde está el mapa. ② Pide `sitemap.xml` y anota tres direcciones. ③ Descarga `index.html` y sigue sus enlaces a `proyectos.html` y `contacto.html`. ④ Pasa lo que entendió al índice: el título, el texto, el idioma y la dirección canónica. Más tarde, en otra fase, ⑤ la persona busca «ilustradora libros infantiles Medellín» y ⑥ recibe una lista ordenada. A la derecha, las tres fases con su nombre; abajo, una nota: «no todas las páginas pasan las tres».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-1))

Para la red que hay por debajo (cómo viaja la petición de Googlebot hasta el servidor), mira [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).

## Lo que más pesa: contenido útil, un `h1` claro, encabezados en orden y textos de enlace que dicen adónde llevan

Antes de cualquier etiqueta, lo que más pesa es el contenido. Google repite en su documentación que sus sistemas buscan mostrar contenido útil, confiable y escrito para personas, no para los buscadores. Para tu página personal, eso quiere decir algo muy concreto: que diga con palabras claras quién eres, qué haces, dónde trabajas y qué has hecho. Si Rocío escribe solo «Hola, bienvenidos», no hay nada que buscar. Si escribe «Ilustradora y diseñadora gráfica en Medellín» y describe sus libros infantiles y carteles, ya responde a lo que alguien podría preguntar.

Lo que aprendiste en el [capítulo 3](https://aaramirez.github.io/paginas-web/03-html-semantico.html) también sirve aquí. Los buscadores leen la estructura igual que un lector de pantalla:

- **Un `h1` claro** por página, que diga de qué trata: «Rocío Andrade» en el inicio, «Proyectos» y «Contacto» en las otras dos.
- **Encabezados en orden**, `h2` y `h3` sin saltos, para que se vean las partes: Experiencia, Habilidades, Formación, Un proyecto destacado.
- **Textos de enlace que dicen adónde llevan** (*anchor text*, el texto visible del enlace). «Ver todos los proyectos» le cuenta al buscador y a la persona qué hay al otro lado. «Haz clic aquí» no cuenta nada. Google usa el texto de los enlaces para entender la página de destino.

Nada de esto es un truco: es lo que hace la página más fácil de leer, y por eso la estructura del capítulo 3 y la accesibilidad del [capítulo 8](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html) ya son la mitad del trabajo.

## El `title` y la `meta description`: lo que aparece en el resultado de búsqueda

Un resultado de Google tiene tres partes. Arriba, una línea con el ícono, el nombre del sitio y la dirección. En medio, el título en azul, que Google llama **enlace de título** (*title link*). Abajo, dos o tres líneas de texto: el **fragmento** (*snippet*). Dos etiquetas del `head` alimentan esas partes.

*Diagrama: **De dónde sale cada parte del resultado.** A la izquierda, el `head` de `index.html` con tres líneas resaltadas: el `title`, la `meta name="description"` y el JSON-LD de `WebSite`. A la derecha, un resultado de búsqueda simulado: arriba, el ícono, «Rocío Andrade» y `rocio-andrade-ejemplo.github.io`; en medio, el título en azul; abajo, el fragmento. Flechas unen cada línea del código con su parte. Junto al fragmento, una nota: «Google elige el texto: a veces la descripción, a veces un trozo de la página». Junto al título, otra: «se corta para que quepa en el ancho de la pantalla».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-2))

El **`title`** es el nombre de la página. Ya lo tenías desde el capítulo 2, pero decía solo «Rocío Andrade». En este capítulo pasa a decir algo más útil:

```
<title>Rocío Andrade · Ilustradora y diseñadora gráfica en Medellín</title>
<meta name="description" content="Ilustro libros infantiles, carteles e identidades de marca. Mira mi experiencia, mis proyectos y escríbeme para tu próximo encargo.">
```

Un buen `title` es único en cada página, describe lo que hay en ella y es corto. Las otras dos páginas dicen «Proyectos · Rocío Andrade» y «Contacto · Rocío Andrade». Google lo usa casi siempre como enlace de título, pero no siempre: si el `title` falta, se repite en todas las páginas o no se parece al contenido, puede armar otro a partir del `h1`, del `og:title`, de los textos de los enlaces que llegan a la página o de otro texto destacado.

La **`meta description`** es un resumen de la página escrito para quien lee el resultado. Google aclara que el fragmento sale sobre todo del contenido de la página, y que usa la descripción cuando le parece que resume mejor lo que la persona buscó. Por eso conviene que sea una frase de verdad, distinta en cada página, y no una lista de palabras.

¿Cuánto mide cada uno? Google dice que no hay un límite de largo, ni para el `title` ni para la descripción, y que corta lo que no cabe **según el ancho de la pantalla**. Mide en píxeles, no en letras, y no publica la cifra: una «m» ocupa más que una «i», y el corte cambia entre un teléfono y un computador. Las cifras que circulan («60 caracteres», «155 caracteres») son estimaciones de terceros. La regla práctica es otra: pon lo importante al principio, para que se lea aunque se corte el final.

> **Laboratorio interactivo: Simulador del resultado de búsqueda: cambia el título y la descripción y mira qué se corta**
>
> El resultado de la página de Rocío, dibujado como lo mostraría un buscador en un computador y en un teléfono. Cambia el `title` y la `meta description`, o elige uno de los ejemplos (el título del capítulo 10, uno demasiado largo, uno lleno de palabras repetidas). La lectura dice cuántos píxeles mide cada texto y si se corta. Simulado: el ancho del corte es una suposición del laboratorio, porque Google no lo publica.
>
> Simulado. El resultado imita el aspecto de un buscador, con la letra Arial a 20 px para el título en computador (18 px en teléfono) y a 14 px para el fragmento. Google no publica dónde corta: este laboratorio supone 600 px de ancho para el título en computador, dos líneas de 600 px para el fragmento en computador y, en teléfono, dos líneas de 330 px para el título y tres para el fragmento. Las cifras son del laboratorio, no de Google.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-lab-1

## `lang`, `alt` en las imágenes, direcciones legibles y la etiqueta `canonical`

Cuatro detalles más del marcado ayudan, sin hacer milagros.

**`lang="es"`** en la etiqueta `html` dice en qué idioma está la página. Lo usan los lectores de pantalla para elegir la voz y el navegador para ofrecer traducción. Google, en cambio, dice que no usa el atributo `lang` para saber el idioma: lo deduce del texto visible. Igual se pone, porque las personas sí lo necesitan.

**El `alt` de las imágenes**, que en el capítulo 8 reescribiste para describir lo que importa, es también lo que un buscador lee de una imagen. Google lo usa, junto con el texto que la rodea, para entender qué muestra y para Google Imágenes. Un `alt` como «Portada de «Cuentos del río»: formas azules y verdes que sugieren agua y piedras» sirve a las dos cosas.

**Direcciones legibles.** `proyectos.html` dice lo que es. `pagina2.html` o `p?id=7` no dicen nada. Google recomienda direcciones con palabras que tengan sentido para las personas, separadas con guiones.

**La etiqueta `canonical`.** A veces una misma página se puede abrir por varias direcciones. La de Rocío, por ejemplo, responde en `https://rocio-andrade-ejemplo.github.io/` y en `https://rocio-andrade-ejemplo.github.io/index.html`. Para el buscador son dos páginas idénticas, y tiene que elegir una. La **URL canónica** (*canonical URL*) es la que tú le sugieres:

```
<link rel="canonical" href="https://rocio-andrade-ejemplo.github.io/">
```

Va con la dirección completa, con `https://` y el dominio: Google acepta rutas relativas, pero recomienda las absolutas. Y es una **sugerencia fuerte**, no una orden: Google la tiene muy en cuenta, pero puede elegir otra si las señales dicen lo contrario. Cada página de Rocío lleva la suya, apuntando a sí misma.

## `robots.txt`, `meta robots` y el mapa del sitio (`sitemap.xml`)

Tres piezas le hablan directamente al rastreador, y se confunden mucho.

*Diagrama: **Tres mensajes para el rastreador.** Tres columnas. Primera, `robots.txt`, en la raíz del sitio: «por dónde puedes pasar»; controla el rastreo, no el índice. Segunda, `meta name="robots" content="noindex"`, dentro de una página: «no guardes esta página»; Googlebot tiene que poder leerla para obedecerla. Tercera, `sitemap.xml`: «estas son mis páginas», una lista de direcciones completas con su fecha. Abajo, en naranja, el error común: bloquear una página en `robots.txt` para sacarla de Google; puede seguir apareciendo sin descripción, porque Google nunca leyó su `noindex`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-3))

**`robots.txt`** es un archivo de texto en la raíz del sitio que dice a los rastreadores qué direcciones pueden visitar. Sigue el **protocolo de exclusión de robots** (*Robots Exclusion Protocol*), que la IETF publicó como el [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) en septiembre de 2022. El de Rocío deja pasar a todos y dice dónde está el mapa:

```
User-agent: *
Allow: /

Sitemap: https://rocio-andrade-ejemplo.github.io/sitemap.xml
```

Lo importante: `robots.txt` **sirve para manejar el rastreo, no para esconder una página**. Google lo dice así: no es un mecanismo para dejar una página fuera de Google. Una página bloqueada puede aparecer igual en los resultados, sin descripción, si otras páginas enlazan a ella. Y como es un archivo público, cualquiera puede leerlo: nunca pongas ahí la lista de lo que quieres ocultar.

Para que una página **no aparezca**, se usa la **`meta robots`** dentro de esa página:

```
<meta name="robots" content="noindex">
```

La de Rocío está en `404.html`: la página de error no tiene por qué salir en un buscador. Si no pones nada, el valor por omisión es `index, follow` (guarda la página y sigue sus enlaces). Ojo con la combinación: si bloqueas en `robots.txt` una página que tiene `noindex`, Googlebot no la lee y nunca ve la orden.

El **mapa del sitio** (*sitemap*) es una lista de las páginas que quieres que el buscador conozca, en un formato XML que define sitemaps.org:

```
<url><loc>https://rocio-andrade-ejemplo.github.io/proyectos.html</loc><lastmod>2026-12-01</lastmod></url>
```

Cada dirección va completa. `lastmod` es la fecha del último cambio importante, y Google la usa solo si es exacta de forma constante. Otros dos campos que verás en tutoriales, `priority` y `changefreq`, Google los ignora. Un mapa admite hasta 50.000 direcciones o 50 MB. Para un sitio de tres páginas bien enlazadas no es imprescindible, porque Googlebot las encuentra siguiendo los enlaces, pero cuesta poco y ayuda cuando el sitio crece.

### Práctica (en el navegador): Lighthouse, categoría SEO: rompe una etiqueta, audita y corrige

Vas a auditar la página de Rocío con **Lighthouse**, que viene dentro de las herramientas del desarrollador de Chrome y Edge, con solo la categoría SEO. Lo mejor es hacerlo sobre tu sitio ya publicado del capítulo 10. Si todavía no lo publicaste, sirve la carpeta en tu computador, porque Lighthouse necesita una dirección `http://` para leer `robots.txt`. En una terminal, dentro de la carpeta `pagina-personal` que descargaste en el capítulo 2:

```
# Windows
cd cap11_buscadores_y_redes
python -m http.server 8000

# macOS y Linux
cd cap11_buscadores_y_redes
python3 -m http.server 8000
```

1. Abre tu dirección publicada, o `http://localhost:8000/`. Abre las herramientas con F12 (en macOS, Cmd+Option+I) y elige la pestaña **Lighthouse** (si no la ves, búscala en el botón `»`).
2. Deja marcada solo la categoría **SEO**, elige el modo de computador (*Desktop*) y pulsa el botón de analizar la carga de la página (*Analyze page load*).
3. Lee la lista de auditorías aprobadas y la sección de comprobaciones manuales.
4. En tu editor, borra la línea de la `meta name="description"` de `index.html`, guarda y vuelve a analizar.
5. Devuelve la línea, guarda y analiza una última vez. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** Lighthouse revisa diez cosas automáticas: que la página no esté bloqueada para indexar, que tenga `title` y `meta description`, que responda con un código HTTP válido, que los enlaces se puedan rastrear y tengan texto descriptivo, que `robots.txt` sea válido, que las imágenes tengan `alt` y que `hreflang` y `canonical` sean válidos. Sin la descripción aparece en rojo «El documento no tiene una metadescripción» y la nota baja; al devolverla, vuelve. Fíjate en lo que **no** mide: si la descripción es buena, si el contenido es útil o si alguien busca lo que escribiste. La auditoría de datos estructurados es manual y no suma puntos. Una nota de 100 en SEO dice que no hay errores de marcado, no que vayas a aparecer primero.

## Datos estructurados con JSON-LD y schema.org: persona, artículo y preguntas frecuentes

Para una persona, «Rocío Andrade, ilustradora en Medellín» es claro. Para un programa es solo texto: ¿Rocío es una persona, una empresa o una calle? Los **datos estructurados** (*structured data*) lo dicen sin ambigüedad, con un bloque en el `head` que usa un vocabulario fijo.

> **Imagínalo así.** Es como la ficha de una biblioteca. El libro tiene su portada, con letras grandes y bonitas, pero el bibliotecario llena además una ficha con casillas fijas: título, autor, año, tema. Nadie la lee por gusto, pero gracias a ella el libro se encuentra.

El vocabulario es **schema.org**, que fundaron Google, Microsoft, Yahoo y Yandex y que hoy mantiene una comunidad abierta. Define tipos (`Person`, `Article`, `Event`, `Product`…) y las propiedades de cada uno (`name`, `jobTitle`, `address`…). El formato que Google recomienda para escribirlo es **JSON-LD** (*JavaScript Object Notation for Linked Data*, notación de objetos de JavaScript para datos enlazados): un bloque `script` que el navegador no ejecuta ni muestra, porque su `type` no es JavaScript. No necesitas saber programar para escribirlo: son pares de «nombre de la casilla» y «valor», entre comillas y separados por comas.

```
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Rocío Andrade",
  "jobTitle": "Ilustradora y diseñadora gráfica",
  "url": "https://rocio-andrade-ejemplo.github.io/",
  "address": { "@type": "PostalAddress", "addressLocality": "Medellín", "addressCountry": "CO" }
}
</script>
```

La página de Rocío tiene dos bloques: este `Person` (con su retrato y sus temas) y un `WebSite` con el nombre del sitio. Google dice que el `WebSite` de la página de inicio es la fuente más importante para elegir el **nombre del sitio** que muestra arriba del título; también mira `og:site_name`, el `title` y los encabezados.

*Diagrama: **De la ficha al resultado.** A la izquierda, el bloque JSON-LD de Rocío con `@type`, `name`, `jobTitle`, `url` y `address`. En medio, la ficha que entiende el programa: un recuadro «Persona» con cuatro casillas llenas. A la derecha, cuatro tipos de schema.org con lo que hace Google con cada uno en diciembre de 2026: `Person` le ayuda a entender quién es, sin un resultado enriquecido propio; `WebSite` le da el nombre del sitio; `Article` sigue en la galería de resultados enriquecidos; `FAQPage` sigue en schema.org, pero Google dejó de mostrarlo el 7 de mayo de 2026. Abajo: «los datos estructurados hacen posible un resultado enriquecido; no lo garantizan».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-4))

Con algunos tipos, Google puede mostrar un **resultado enriquecido** (*rich result*): estrellas de una reseña, el horario de un evento, la foto y el tiempo de una receta. La lista vigente está en la galería de datos estructurados de Google, y cambia. Vale la pena mirar los tres tipos que nombra el temario:

- **Persona (`Person`).** No tiene un resultado enriquecido propio en la galería. Sirve para que Google entienda quién es la persona de la página. Google sí tiene uno para páginas de perfil (`ProfilePage`), pensado para perfiles en foros y redes, páginas de autor y páginas «acerca de mí» de un blog.
- **Artículo (`Article`, `NewsArticle` o `BlogPosting`).** Sigue en la galería. No tiene propiedades obligatorias; Google recomienda `headline`, `image`, `datePublished`, `dateModified` y `author`. Si Rocío escribiera en un blog cómo hizo «Cuentos del río», ese sería su tipo.
- **Preguntas frecuentes (`FAQPage`).** Es el mejor ejemplo de que las reglas cambian. En septiembre de 2023 Google empezó a mostrarlo solo para sitios de gobierno y de salud conocidos. Desde el 7 de mayo de 2026 dejó de mostrarlo para todos los sitios, y en junio quitó su informe de Search Console y su soporte en la prueba de resultados enriquecidos. Google dice que sigue leyendo el marcado para entender la página, y schema.org sigue definiendo el tipo, pero ya no cambia cómo se ve tu resultado.

Dos reglas valen para todos: lo que dice el JSON-LD tiene que estar también en la página visible, y tener datos válidos no garantiza nada, porque Google decide si muestra un resultado enriquecido.

> **Laboratorio interactivo: Generador de JSON-LD: llena los datos de la página personal y mira el bloque que resulta**
>
> Elige el tipo (persona, artículo o preguntas frecuentes) y llena las casillas, que empiezan con los datos de Rocío. El bloque JSON-LD se escribe solo, listo para pegar en el `head`, y la lectura dice si el JSON es válido, qué casillas faltan y qué hace Google con ese tipo hoy.
>
> Las casillas empiezan con los datos de la página de Rocío. El artículo y las preguntas frecuentes son ejemplos: Rocío no tiene blog ni página de preguntas. Lo que dice el laboratorio sobre Google es lo que publica su documentación en diciembre de 2026.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-lab-3

### Práctica (en el navegador): Los datos estructurados de Rocío en la prueba de Google y en el validador de schema.org

Vas a probar el JSON-LD de la página sin publicarla, pegando el código. Usarás dos herramientas gratuitas: la **prueba de resultados enriquecidos** de Google, que dice qué resultados enriquecidos de Google podría tener la página, y el **validador de schema.org**, que revisa cualquier tipo de schema.org.

1. Abre `cap11_buscadores_y_redes/index.html` en tu editor, selecciona todo el texto y cópialo.
2. Entra a `https://search.google.com/test/rich-results`, elige la pestaña **Código**, pega y pulsa **Probar código**.
3. Entra a `https://validator.schema.org/`, elige **Fragmento de código** (o cierra el cuadro y pega en el editor de la izquierda) y pulsa el botón de ejecutar.
4. En el editor, cambia `"@type": "Person"` por `"@type": "Persona"`, copia otra vez la página y repite el paso 3. Después, devuelve el cambio.

**Qué observar:** el validador de schema.org encuentra dos elementos, `Person` y `WebSite`, con 0 errores y 0 advertencias, y muestra cada casilla con su valor (al probarlo para este capítulo, sin cuenta ni registro). Con `Persona`, marca 1 error en esa línea, porque el tipo no existe en schema.org: el vocabulario es en inglés. La prueba de Google solo informa los tipos de su galería, y `Person` y `WebSite` no producen un resultado enriquecido, así que no esperes ver uno. Google documenta que la prueba acepta código pegado, pero al probarla para este capítulo, sin una sesión de Google iniciada, respondió «Se ha producido un error. Inicia sesión e inténtalo de nuevo». Si te pasa, inicia sesión con una cuenta de Google o quédate con el validador de schema.org, que no la pide.

## Open Graph (`og:title`, `og:description`, `og:image`) y las tarjetas de X: la vista previa en redes y chats

Cuando pegas un enlace en WhatsApp, Facebook, LinkedIn o X, la aplicación muestra una **vista previa** (*link preview*): una tarjeta con una imagen, un título y a veces una frase. La aplicación descargó tu página, leyó unas etiquetas del `head` y armó la tarjeta con ellas.

*Diagrama: **De dónde sale cada parte de la tarjeta al compartir.** Arriba, una secuencia con tres participantes: la persona que pega el enlace en un chat, el servidor de la aplicación y el sitio de Rocío. ① La persona pega `https://rocio-andrade-ejemplo.github.io/`. ② La aplicación pide la página y lee el `head`. ③ Pide `og:image`, la imagen `compartir.jpg`. ④ Dibuja la tarjeta y la guarda en su caché. Abajo, la tarjeta armada con flechas desde cada etiqueta: `og:image` a la imagen, `og:title` al título, `og:description` a la frase y `og:url` al dominio que aparece debajo. Al lado, en naranja: «la aplicación guarda la tarjeta; si cambias las etiquetas, puede seguir mostrando la vieja».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-5))

Esas etiquetas siguen el **protocolo Open Graph** (*Open Graph protocol*), que nació en Facebook y hoy leen casi todas las redes y aplicaciones de mensajería. Según ogp.me, cuatro son obligatorias: `og:title`, `og:type`, `og:image` y `og:url`. Otras son opcionales y recomendadas, como `og:description`, `og:site_name` y `og:locale`. Las de Rocío:

```
<meta property="og:type" content="profile">
<meta property="og:title" content="Rocío Andrade · Ilustradora y diseñadora gráfica">
<meta property="og:description" content="Libros infantiles, carteles e identidades de marca. Mira mis proyectos.">
<meta property="og:image" content="https://rocio-andrade-ejemplo.github.io/img/compartir.jpg">
<meta property="og:image:alt" content="Retrato ilustrado de Rocío Andrade junto a su nombre">
<meta property="og:url" content="https://rocio-andrade-ejemplo.github.io/">
<meta name="twitter:card" content="summary_large_image">
```

Tres detalles: las etiquetas Open Graph usan `property`, no `name`; la imagen y la dirección van completas, porque la aplicación lee la página desde fuera; y `og:type` es `profile`, el tipo que ogp.me define para una persona (para una página cualquiera se usa `website`, como en Proyectos).

**X** (antes Twitter) tiene sus propias etiquetas, las **tarjetas** (*cards*), que empiezan con `twitter:`. Su documentación explicaba que, si falta una etiqueta `twitter:`, X usa la de Open Graph equivalente: `og:title` para el título, `og:description` para la frase, `og:image` para la imagen. Por eso Rocío solo agrega una: `twitter:card` con `summary_large_image`, que pide la tarjeta con la imagen grande. Sin ella, X puede mostrar la tarjeta chica (`summary`), con una miniatura cuadrada al lado. Esa documentación ya no está en la dirección de siempre, `developer.x.com`, que ahora lleva a la portada general; los datos de este capítulo salen de la copia de enero de 2025 que guarda el Internet Archive. X también cambió varias veces cómo dibuja las tarjetas: en octubre de 2023 quitó el titular y dejó solo la imagen con el dominio encima, y desde entonces ha probado otras versiones, con el título en letra pequeña sobre la imagen.

Dos herramientas oficiales muestran cómo ve tu página cada red: el **Depurador de contenido compartido** (*Sharing Debugger*) de Meta y el **Post Inspector** de LinkedIn. Las dos piden iniciar sesión. Sirven además para pedirle a la red que vuelva a leer la página, porque las tarjetas se guardan: si cambias la imagen, la red puede seguir mostrando la vieja durante días. Meta aclara que guarda las imágenes por su dirección, así que para cambiarla de verdad conviene subirla con otro nombre.

> **Laboratorio interactivo: Vista previa al compartir: edita las etiquetas Open Graph y mira la tarjeta en un chat, en Facebook, en LinkedIn y en X**
>
> Cambia el título, la descripción y la imagen de la tarjeta, o quita la etiqueta `twitter:card`, y mira cómo quedaría el enlace de Rocío en cuatro lugares. La lectura explica de qué etiqueta salió cada parte y qué pasa cuando falta una. Simulado: cada aplicación dibuja a su manera y cambia su diseño sin avisar.
>
> Simulado. Las cuatro tarjetas imitan cómo arman la vista previa un chat (como WhatsApp), Facebook, LinkedIn y X, pero cada aplicación dibuja a su manera y cambia su diseño sin avisar. Las imágenes son `compartir.jpg` (1200 × 630) y `rocio.jpg` (800 × 800) de la carpeta `cap11_buscadores_y_redes/`, reducidas.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-lab-2

### Práctica (en el navegador): El `head` de un sitio de noticias: título, descripción, Open Graph y JSON-LD

Vas a mirar, sin cambiar nada, cómo etiqueta su página un sitio grande. Elige la portada o una nota de un sitio de noticias que leas, por ejemplo `https://www.bbc.com/mundo`.

1. Abre una nota (no la portada) y abre las herramientas con F12 (en macOS, Cmd+Option+I). En el panel **Elementos** (*Elements*), despliega el `head` con el triángulo.
2. Pulsa Ctrl+F (en macOS, Cmd+F) dentro del panel y busca, uno por uno: `<title`, `name="description"`, `rel="canonical"`, `og:image` y `ld+json`. Cada búsqueda resalta la línea.
3. Haz clic en el triángulo del `script` con `ld+json` para leer su contenido. Busca su `@type`.
4. Copia la dirección de la nota y pégala en un chat contigo mismo (en WhatsApp, por ejemplo, el chat con tu propio número). Compara la tarjeta con lo que encontraste.
5. Abre `https://www.bbc.com/robots.txt` en otra pestaña y busca las líneas `Sitemap:`.

**Qué observar:** el `title` de la nota casi nunca es igual a su `og:title`: uno está escrito para el resultado de búsqueda y el otro para la tarjeta. El JSON-LD suele ser de tipo `NewsArticle` o `Article`, con `headline`, `datePublished`, `author` e `image`, las propiedades que recomienda Google. La tarjeta del chat usa la `og:image` y el `og:title`. El `robots.txt` de un sitio grande es largo: bloquea zonas internas para los rastreadores y apunta a varios mapas del sitio. Cada sitio etiqueta distinto, y lo que encuentres puede cambiar de un día a otro.

## La imagen para compartir: tamaño, proporción y peso

La imagen es lo que más se ve de la tarjeta, y cada red la recorta a su manera. Conviene una hecha para compartir, distinta del retrato.

*Diagrama: **Lo que pide cada red para la imagen.** Una tabla con tres filas y una cuarta resaltada. Facebook (Meta): al menos 1200 × 630 para pantallas de alta resolución, mínimo 600 × 315 para la tarjeta grande y 200 × 200 en absoluto, proporción cercana a 1,91:1, hasta 8 MB. LinkedIn: mínimo 1200 × 627, proporción 1,91:1, hasta 5 MB; si mide menos de 401 píxeles de ancho, se ve como miniatura. X con `summary_large_image`: proporción 2:1, de 300 × 157 a 4096 × 4096, menos de 5 MB, en JPG, PNG, WebP o GIF (sin SVG). Fila resaltada: `compartir.jpg` de Rocío, 1200 × 630 (1,90:1), JPEG, 46.633 bytes, medida en el proyecto. A la derecha, la imagen de Rocío con un marco punteado al centro: «lo importante va lejos de los bordes, porque cada red recorta distinto».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html#11-diagrama-6))

La de Rocío, `img/compartir.jpg`, mide **1200 × 630 píxeles**, muy cerca de la proporción de 1,91:1 que recomiendan Meta y LinkedIn. Tiene su retrato a la izquierda y su nombre y oficio en letras grandes a la derecha, lejos de los bordes, para que se lean aunque la red recorte un poco o la muestre chica en un teléfono. Pesa 46.633 bytes, unos 46 kB (medido en el proyecto): muy por debajo de los límites, y así se descarga rápido en cualquier conexión.

Tres consejos que salen de esas reglas:

- **No uses el retrato cuadrado.** Una imagen de 800 × 800 en una tarjeta de 1,91:1 queda recortada arriba y abajo, o se muestra como miniatura. Lo verás en el laboratorio de la tarjeta.
- **No uses SVG.** X no lo acepta y muchas aplicaciones tampoco. JPEG o PNG son lo seguro. Para la compresión, sirven las mismas herramientas del [capítulo 5](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html), como Squoosh.
- **Agrega `og:image:alt`.** ogp.me pide describir el contenido de la imagen cada vez que se usa `og:image`, y X lo lee para quienes usan lector de pantalla. Las etiquetas `og:image:width` y `og:image:height` ayudan a que la aplicación reserve el espacio antes de descargarla.

## Google Search Console: dar de alta el sitio, enviar el mapa y ver qué búsquedas te traen visitas

Para saber qué ve Google de tu sitio publicado está **Google Search Console**, un servicio gratuito para dueños de sitios. A diferencia de las prácticas del curso, **pide una cuenta de Google** y **verificar** que el sitio es tuyo, para que nadie más vea sus datos.

Hay dos tipos de propiedad. La de **dominio** abarca todas las direcciones de un dominio y solo se verifica con un registro DNS, que no puedes agregar en una dirección `github.io`, porque el dominio es de GitHub. La de **prefijo de URL** abarca las direcciones que empiezan igual (por ejemplo, `https://rocio-andrade-ejemplo.github.io/`) y se verifica de varias formas. Las dos más sencillas para un sitio estático:

- **Subir un archivo HTML** que te da Search Console, por ejemplo `google1234abcd.html`, a la raíz del sitio, junto a `index.html`, y publicar.
- **Agregar una etiqueta `meta`** que te da Search Console en el `head` de la página de inicio y publicar.

Con un dominio propio, como `rocioandrade.example`, ya podrías usar el registro DNS que viste en el [capítulo 10](https://aaramirez.github.io/paginas-web/10-publicar.html). Una vez verificado, Search Console sirve para tres cosas:

1. **Enviar el mapa del sitio**, en el informe Sitemaps: escribes `sitemap.xml` y Google lo lee. No acelera nada por sí solo, pero te avisa si hay errores.
2. **Ver si una página está indexada** con la herramienta de inspección de URL, y pedir que la rastreen de nuevo después de un cambio.
3. **Ver qué búsquedas te traen visitas**, en el informe Rendimiento: las consultas por las que apareció tu sitio, cuántas veces se mostró (impresiones), cuántas personas hicieron clic, el porcentaje de clics y la posición promedio.

Bing tiene uno equivalente, Bing Webmaster Tools, que también pide cuenta. En un sitio nuevo, los datos tardan en aparecer y al principio son pocos.

## Lo que no sirve: palabras clave repetidas, texto oculto y promesas de «primer lugar en Google»

Hay una larga historia de trucos para engañar a los buscadores. Hoy casi todos son inútiles y algunos son castigados: Google publica unas **políticas sobre spam** que describen lo que puede bajar o sacar a un sitio de los resultados.

- **Repetir palabras clave** (*keyword stuffing*, relleno de palabras clave): un `title` como «Ilustradora Medellín, ilustradora Colombia, ilustración Medellín, ilustradora barata» o un párrafo con la lista de ciudades donde quieres aparecer. Google lo nombra entre sus ejemplos de spam: repetir palabras o frases tanto que suena poco natural.
- **Texto oculto** (*hidden text*): letras blancas sobre fondo blanco, texto detrás de una imagen, texto movido fuera de la pantalla con CSS o con tamaño u opacidad en cero, con palabras que solo están ahí para el buscador. También está en la lista de spam.
- **La `meta keywords`**: `<meta name="keywords" content="…">` fue útil en los años noventa. Google dice que no la usa en absoluto, ni para indexar ni para ordenar.
- **Las promesas de «primer lugar en Google»**: Google advierte que nadie puede garantizar el primer puesto y que desconfíes de quien lo prometa.

Lo que funciona es lento: escribir algo útil, marcarlo bien y que otras personas lo enlacen porque les sirvió. Una página personal no le ganará a un medio grande, pero sí puede aparecer cuando alguien busca tu nombre o lo que haces en tu ciudad.

> **En la práctica.** En un sitio con decenas de páginas, nadie copia a mano el bloque Open Graph en cada una: lo arma una plantilla. Por ejemplo, Jekyll, el generador que usa GitHub Pages, tiene `jekyll-seo-tag`, que escribe el `title`, la descripción, el `canonical`, las etiquetas Open Graph y de X y un JSON-LD a partir de los datos de cada página. Cómo se arma un sitio así está en [«Sitios con Jekyll y GitHub Pages»](https://aaramirez.github.io/jekyll/temario.html). Las aplicaciones hechas con JavaScript tienen otro problema, porque su HTML llega casi vacío; cómo se indexa una aplicación de una sola página está en [«Aplicaciones web»](https://aaramirez.github.io/aplicaciones-web/11-spa.html), y lo rápido que carga una página, que Google también tiene en cuenta, en [«Frontend»](https://aaramirez.github.io/frontend/10-rendimiento.html).

## Lo que te llevas

**Escribir para las personas y etiquetar para las máquinas: el buscador y la red social leen el `head`.** Un buscador rastrea las páginas siguiendo enlaces y mapas, guarda en su índice lo que entendió y ordena los resultados por lo útiles que son para cada búsqueda. Lo que más pesa es el contenido: un texto claro, un `h1` por página, encabezados en orden y enlaces que dicen adónde llevan. El `title` y la `meta description` proponen el resultado de búsqueda, aunque Google puede cambiarlos y corta lo que no cabe en píxeles. El `canonical` sugiere la dirección principal, `robots.txt` maneja el rastreo, `noindex` saca una página del índice y `sitemap.xml` lista tus páginas. El JSON-LD describe la página con el vocabulario de schema.org y hace posibles algunos resultados enriquecidos, que Google cambia con el tiempo, como pasó con las preguntas frecuentes. Las etiquetas Open Graph y `twitter:card` arman la tarjeta al compartir, con una imagen de 1200 × 630 que pese poco. Y Search Console, con una cuenta y el sitio verificado, te dice cómo te ve Google. La página de Rocío está terminada: ahora cambia sus datos por los tuyos.

## Pruébate

### Pruébate

- **¿Cuáles son las tres etapas de un buscador y qué pasa en cada una?**
  Respuesta: Rastrear: un rastreador como Googlebot descarga las páginas siguiendo enlaces y mapas del sitio. Indexar: el buscador analiza la página y guarda lo que entendió en su índice. Mostrar resultados: ante una búsqueda, toma del índice las páginas que responden y las ordena por relevancia y calidad.
- **¿Por qué no se puede decir «el `title` tiene que tener 60 caracteres»?**
  Respuesta: Porque Google no pone un límite de largo y corta según el ancho de la pantalla, medido en píxeles: una «m» ocupa más que una «i» y el corte cambia entre teléfono y computador. Google no publica la cifra; lo práctico es poner lo importante al principio.
- **Quieres que `borrador.html` no aparezca en Google. ¿La bloqueas en `robots.txt` o le pones `noindex`?**
  Respuesta: `noindex` en una `meta robots` dentro de la página. `robots.txt` maneja el rastreo, no el índice: una página bloqueada puede aparecer igual, sin descripción, y además Googlebot no podría leer su `noindex`.
- **¿Para qué sirve la etiqueta `canonical` y por qué es una sugerencia y no una orden?**
  Respuesta: Dice cuál es la dirección principal cuando una página se abre por varias (por ejemplo, con y sin `index.html`). Google la toma como una señal fuerte, pero puede elegir otra dirección si las demás señales apuntan a ella.
- **Rocío quita `twitter:card` pero deja todas las etiquetas `og:`. ¿Qué pasa en X?**
  Respuesta: X toma el título, la descripción y la imagen de las etiquetas `og:` equivalentes, pero sin `twitter:card` puede mostrar la tarjeta chica (`summary`), con una miniatura, en lugar de la imagen grande.
- **¿Por qué agregar un bloque `FAQPage` ya no cambia cómo se ve tu página en Google?**
  Respuesta: Porque Google limitó ese resultado enriquecido a sitios de gobierno y de salud en septiembre de 2023 y dejó de mostrarlo del todo desde el 7 de mayo de 2026. Google todavía lee el marcado para entender la página, pero ya no lo convierte en un resultado enriquecido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el atributo `hreflang` y cuándo lo necesita un sitio que tiene la misma página en varios idiomas?
   Pista: busca «hreflang Google Search Central».
2. ¿Qué es el «presupuesto de rastreo» (*crawl budget*) y por qué a un sitio de tres páginas no le preocupa?
   Pista: busca «crawl budget large sites Google».
3. ¿Qué significan las siglas E-E-A-T que usa Google para hablar de contenido confiable, y quiénes las usan para evaluar resultados?
   Pista: busca «E-E-A-T search quality rater guidelines».
4. ¿Qué son las redirecciones 301 y 302, y cuál conviene cuando una página cambia de dirección para no perder lo ganado en el buscador?
   Pista: busca «301 vs 302 redirect SEO».
5. ¿Qué es el archivo `llms.txt` que algunos sitios publican para los modelos de lenguaje, y qué dice Google sobre él?
   Pista: busca «llms.txt Google Search Central».

## Para saber más

### Para saber más

- [Guía avanzada sobre cómo funciona la Búsqueda de Google](https://developers.google.com/search/docs/fundamentals/how-search-works?hl=es) · rastreo, indexación y resultados, contados por Google
- [Guía de optimización en buscadores (SEO) para principiantes](https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=es) · el punto de partida oficial de Google: títulos, descripciones, enlaces e imágenes
- [Galería de datos estructurados](https://developers.google.com/search/docs/appearance/structured-data/search-gallery?hl=es) · los resultados enriquecidos que Google mantiene hoy
- [The Open Graph protocol](https://ogp.me/) · la referencia de las etiquetas og:, con los tipos y sus propiedades, en inglés
- [Schema.org](https://schema.org/) · el vocabulario de los datos estructurados, con cada tipo y sus propiedades, en inglés
- [Introducción a robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=es) · para qué sirve y para qué no
