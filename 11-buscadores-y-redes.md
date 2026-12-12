---
titulo: "Que Google te encuentre y se vea bien al compartir"
curso: "Páginas web"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
