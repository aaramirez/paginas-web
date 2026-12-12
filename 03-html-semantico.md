---
titulo: "HTML semántico"
curso: "Páginas web"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/paginas-web/03-html-semantico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
