---
titulo: "Maquetación con Flexbox y Grid"
curso: "Páginas web"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/paginas-web/06-flexbox-y-grid.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
