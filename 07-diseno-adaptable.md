---
titulo: "Diseño adaptable y unidades"
curso: "Páginas web"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/paginas-web/07-diseno-adaptable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
