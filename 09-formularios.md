---
titulo: "Formularios en HTML puro"
curso: "Páginas web"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/paginas-web/09-formularios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
