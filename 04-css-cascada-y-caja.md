---
titulo: "CSS: cascada, especificidad y modelo de caja"
curso: "Páginas web"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
