---
titulo: "Texto, color e imágenes"
curso: "Páginas web"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
