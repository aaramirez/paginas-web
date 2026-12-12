---
titulo: "Cómo llega una página a tu pantalla"
curso: "Páginas web"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/paginas-web/01-del-url-al-pixel.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
