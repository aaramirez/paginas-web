---
titulo: "Accesibilidad del marcado"
curso: "Páginas web"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
