---
titulo: "Tu primera página y las herramientas del navegador"
curso: "Páginas web"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
