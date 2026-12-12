---
titulo: "Publicar gratis un sitio estático"
curso: "Páginas web"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/paginas-web/10-publicar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Publicar gratis un sitio estático

*La página de Rocío Andrade ya está completa, pero vive en una carpeta de su computador: nadie más la puede ver. Este capítulo la saca a internet sin pagar nada. Primero, qué hace un servidor con una página estática como esta. Después, lo mínimo de Git para subirla a GitHub, GitHub Pages paso a paso y la alternativa de arrastrar la carpeta a Netlify. Al final, un dominio propio con HTTPS y una revisión antes de publicar: enlaces rotos, peso de las imágenes y accesibilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/paginas-web/10-publicar.html.

Durante nueve capítulos, la página de Rocío creció en una carpeta: tres páginas HTML, una hoja de estilos y unas imágenes. Se abre con doble clic y se ve bien. Pero la dirección que muestra el navegador empieza con `file:///C:/Users/…`: es un archivo de tu disco, y solo existe para ti. Si le mandas ese enlace a alguien, en su computador no hay nada.

Publicar es copiar esa carpeta a un computador que está siempre encendido, conectado a internet, y que entrega los archivos a quien los pida. Para una página como la de Rocío, eso se consigue gratis, en una tarde, y sin saber administrar servidores.

> **Imagínalo así.** Imagina dos negocios de la misma calle. Uno es un restaurante: cada cliente pide algo distinto y la cocina prepara cada plato en el momento. El otro es un exhibidor de folletos en la entrada de un museo: los folletos ya están impresos, todos iguales, y quien llega toma uno. El restaurante necesita cocineros; el exhibidor solo necesita que alguien lo llene de vez en cuando. Una página estática es el exhibidor de folletos.

La carpeta de este capítulo es `cap10_publicar/`. Respecto de `cap09_formularios/`, agrega una página `404.html`, un `README.md` con los pasos para publicar y un archivo opcional, `revisar.py`, para revisar el sitio antes de subirlo.

## Qué es un sitio estático y qué es un servidor de archivos

Un **sitio estático** (*static site*) es un sitio cuyos archivos ya están listos antes de que alguien los pida: el servidor los entrega tal como están, iguales para todas las personas. La página de Rocío es estática: `index.html` dice lo mismo para ti, para mí y para su próximo cliente. Un **sitio dinámico** (*dynamic site*), en cambio, arma cada página en el momento, con un programa que corre en el servidor: una tienda que muestra tu carrito, un banco que muestra tu saldo.

El computador que entrega los archivos de un sitio estático se llama **servidor de archivos** (*file server*) o, más en general, **servidor web** (*web server*). Su trabajo es casi mecánico. Recibe una petición por una dirección, busca el archivo que corresponde y lo devuelve. La regla para encontrarlo es la misma que usaste con las rutas relativas desde el [capítulo 2](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html): la ruta del URL es la ruta dentro de la carpeta.

| Lo que pide el navegador | Lo que entrega el servidor |
|---|---|
| `https://rocio-andrade-ejemplo.github.io/` | `index.html` de la raíz |
| `…github.io/proyectos.html` | `proyectos.html` |
| `…github.io/css/estilos.css` | `estilos.css` de la carpeta `css` |
| `…github.io/no-existe.html` | `404.html`, con el código 404 |

Dos detalles de esa tabla. Cuando la ruta termina en `/`, el servidor entrega el `index.html` de esa carpeta: por eso la página de inicio se llama así. (Esa regla es del servidor: en tu disco, con doble clic, una ruta que termina en `/` muestra el listado de la carpeta. Por eso los enlaces de Rocío a Inicio dicen `index.html` y funcionan en los dos lados.) Y cuando no encuentra el archivo, responde con el código **404** (*Not Found*, no encontrado) y, si existe, con una página `404.html`. La de Rocío dice «Esta página no existe» y ofrece un enlace al inicio, en lugar de dejar a la persona frente a un mensaje en inglés.

Mira las rutas de `404.html`: empiezan con `/`, como `/css/estilos.css`. Las demás páginas de Rocío usan rutas relativas (`css/estilos.css`), pero esta no puede, porque el servidor la entrega en **cualquier** dirección que no existe. Si alguien pide `…github.io/proyectos/2023/viejo.html`, una ruta relativa buscaría los estilos en `proyectos/2023/css/`, que no existe. La barra inicial dice «desde la raíz del sitio», y funciona desde cualquier lugar. El precio: si abres `404.html` con doble clic, se ve sin estilo, porque en tu disco la raíz es `C:\` o `/`. Publicada, se ve bien.

¿Por qué esto importa para publicar gratis? Porque entregar archivos es barato. No hay programa que correr ni base de datos que cuidar, y el mismo archivo se puede copiar a servidores de todo el mundo para que llegue rápido. Por eso varias empresas lo regalan para sitios pequeños: GitHub Pages, Netlify, Cloudflare Pages y otros. La contracara la viste en el capítulo anterior: un sitio estático no puede recibir un formulario por sí mismo, y por eso el de Rocío envía a un servicio externo. (Cómo encuentra el navegador al servidor, con DNS e IP, está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).)

*Diagrama: **El exhibidor y la cocina.** Dos franjas. Arriba, el sitio estático de Rocío: tres personas piden `https://rocio-andrade-ejemplo.github.io/`, y el servidor de archivos les entrega a las tres el mismo `index.html`, sacado de una carpeta con `index.html`, `proyectos.html`, `contacto.html`, `404.html`, `css/` e `img/`. Abajo, un sitio dinámico: tres personas piden «mi carrito», y un programa en el servidor consulta una base de datos y arma una página distinta para cada una. A la derecha, lo que cuesta cada uno: arriba «copiar archivos: gratis para sitios pequeños»; abajo «un programa siempre encendido y una base de datos».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-1))

## Lo mínimo de Git para publicar, con los comandos de cada sistema operativo (Git a fondo está en DevOps)

Para que GitHub publique tu página, primero tus archivos tienen que estar en GitHub. Hay dos caminos: subirlos con el navegador (lo verás al final de esta sección) o con Git. Vale la pena conocer Git, porque es lo que usan casi todos los sitios del mundo para guardar su código, y porque después cada cambio se publica con tres comandos.

**Git** es un programa de **control de versiones** (*version control*): guarda fotos sucesivas de una carpeta, cada una con una nota que dice qué cambió. Si un día rompes algo, vuelves a la foto anterior. La carpeta que Git vigila se llama **repositorio** (*repository*, o *repo*), y cada foto, un **commit** (confirmación). **GitHub** es otra cosa: un sitio web que guarda copias de repositorios en internet, y que además puede publicarlos como página web. Git es el programa; GitHub, el lugar.

> **Imagínalo así.** Piensa en un álbum de fotos de una obra en construcción. Antes de cada foto, eliges qué entra en el cuadro (preparar); después tomas la foto y le escribes una nota al reverso (confirmar). El álbum vive en tu casa. Cuando quieres que otros lo vean, llevas una copia a una galería (enviar). Git es la cámara y el álbum; GitHub, la galería.

Para publicar te bastan cinco comandos:

- `git init` convierte la carpeta en un repositorio (crea una carpeta oculta `.git` donde guarda las fotos).
- `git add` elige qué archivos entran en la próxima foto. Con un punto, `git add .`, entran todos los de la carpeta.
- `git commit` toma la foto, con una nota entre comillas.
- `git remote add` le dice a Git la dirección del repositorio en GitHub, con un apodo, que por costumbre es `origin`.
- `git push` envía las fotos nuevas a GitHub.

Hay mucho más (ramas, fusiones, volver atrás, trabajar en equipo), y está en el curso [«DevOps»](https://aaramirez.github.io/devops/temario.html). Para tu página, esto alcanza.

*Diagrama: **Tres lugares y tres comandos.** Cuatro columnas de izquierda a derecha: tu carpeta (los archivos que editas), el área de preparación, el historial local (la carpeta `.git`) y el repositorio en GitHub. Flechas entre ellas: `git add .` lleva los archivos de la carpeta al área de preparación; `git commit -m "Primera versión de mi página"` los guarda como una foto en el historial; `git push` copia las fotos nuevas a GitHub. Las tres primeras columnas están en una franja «en tu computador»; la cuarta, en una franja «en internet». Encima, una sola vez al principio: `git init` y `git remote add origin`.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-2))

**Antes de empezar**, necesitas tres cosas:

1. **Git instalado.** En Windows, descarga el instalador de Git para Windows desde git-scm.com (trae Git Bash y el administrador de credenciales). En macOS, el comando `xcode-select --install` instala las herramientas de Apple, que incluyen Git. En Linux, viene en el gestor de paquetes. Para comprobarlo, `git --version` debe responder con un número de versión; para `git init -b main` necesitas la 2.28 o más nueva.
2. **Una cuenta gratuita en GitHub**, en github.com. Elige bien el usuario: va a ser parte de tu dirección.
3. **Tu carpeta**, en un lugar fijo. Copia `cap10_publicar` a tus Documentos con el nombre `mi-pagina` y cambia los datos de Rocío por los tuyos.

```
# Windows
winget install --id Git.Git -e --source winget

# macOS
xcode-select --install

# Linux (Debian y Ubuntu)
# Linux (Fedora)
sudo apt install git
sudo dnf install git
```

(En Windows, si no tienes `winget`, usa el instalador de git-scm.com.) Después, solo la primera vez en ese computador, dile a Git quién eres. El nombre y el correo quedan escritos en cada commit, y GitHub los muestra en tu repositorio público:

```
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

Ahora sí, los cinco comandos. Abre la terminal (en Windows, PowerShell o Git Bash; en macOS y Linux, Terminal), entra en tu carpeta y ejecútalos uno a uno. Cambia `TU-USUARIO` por tu usuario de GitHub; para Rocío sería `rocio-andrade-ejemplo`. El último lo dejas para después de crear el repositorio en GitHub, en la sección siguiente.

```
# Windows (PowerShell)
cd "$HOME\Documents\mi-pagina"
git init -b main
git add .
git commit -m "Primera versión de mi página"
git remote add origin https://github.com/TU-USUARIO/TU-USUARIO.github.io.git
git push -u origin main

# macOS y Linux
cd ~/Documents/mi-pagina
git init -b main
git add .
git commit -m "Primera versión de mi página"
git remote add origin https://github.com/TU-USUARIO/TU-USUARIO.github.io.git
git push -u origin main
```

El `-b main` de `git init` le pone a la rama principal el nombre `main`, el mismo que espera GitHub. El `-u` de `git push` deja recordado adónde enviar: la próxima vez basta `git push`.

Así respondió Git en esta máquina, con Git 2.53 en Windows, sobre una copia de `cap10_publicar` en una carpeta de prueba. Para no publicar nada, el `push` fue a un repositorio de prueba en el mismo disco (`../remoto-de-prueba.git`) en lugar de GitHub. Con GitHub, la línea `To` muestra la dirección de tu repositorio y antes aparecen unas líneas que cuentan el avance del envío:

```
[main (root-commit) 27a740b] Primera versión de mi página
 18 files changed, 740 insertions(+)
 create mode 100644 404.html
 create mode 100644 README.md
 create mode 100644 contacto.html
 create mode 100644 css/estilos.css
 …
 create mode 100644 proyectos.html
 create mode 100644 revisar.py
To ../remoto-de-prueba.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

En Windows, `git add` puede avisar `LF will be replaced by CRLF` por cada archivo. Es un aviso sobre la forma de marcar el fin de línea en Windows y en los demás sistemas; no es un error, y la página funciona igual. El número `27a740b` es el identificador de la foto: el tuyo será otro.

La primera vez que hagas `git push` a GitHub, Git te pedirá entrar a tu cuenta. GitHub ya no acepta tu contraseña en la terminal. En Windows, Git para Windows trae el administrador de credenciales (*Git Credential Manager*), que abre una ventana del navegador para que entres. En macOS y Linux, lo más sencillo es GitHub CLI: instalas el programa `gh` y corres `gh auth login`, que también abre el navegador. Es un paso de una sola vez.

Desde ahí, cada cambio se publica con tres comandos: `git add .`, `git commit -m "Qué cambiaste"` y `git push`. En la prueba, después de cambiar una frase de `index.html`, Git respondió `1 file changed, 1 insertion(+), 1 deletion(-)`: solo viaja lo que cambió.

**Sin Git.** Si prefieres no usar la terminal, GitHub deja subir archivos con el navegador: en la página del repositorio, el botón «Add file» tiene la opción «Upload files», donde arrastras los archivos (también carpetas) y confirmas con una nota. GitHub hace el commit por ti. Admite hasta 100 archivos a la vez y 25 MiB por archivo, de sobra para una página personal. Cada cambio posterior es volver a subir el archivo que cambiaste.

## GitHub Pages paso a paso (un sitio con plantillas y muchas páginas está en Jekyll y GitHub Pages)

**GitHub Pages** es el servicio de GitHub que publica como sitio web los archivos de un repositorio. Es gratuito y entrega todo por HTTPS. Hay dos clases de sitio: el **sitio de usuario** (*user site*), uno por cuenta, que vive en `https://TU-USUARIO.github.io/`, y los **sitios de proyecto** (*project sites*), uno por repositorio, que viven en una subcarpeta: `https://TU-USUARIO.github.io/nombre-del-repositorio/`. Para tu página personal, el de usuario: la dirección es más corta y la `404.html`, con sus rutas desde la raíz, funciona tal cual.

Estos son los pasos, según la documentación actual de GitHub:

1. **Crea el repositorio.** En github.com, con tu sesión abierta, el botón «New» (o el «+» de arriba a la derecha y «New repository»). El nombre tiene que ser exactamente `TU-USUARIO.github.io`, todo en minúsculas aunque tu usuario tenga mayúsculas: el de Rocío sería `rocio-andrade-ejemplo.github.io`. Elige **Public**: con una cuenta gratuita, GitHub Pages solo publica repositorios públicos. Deja sin marcar las opciones de agregar README, `.gitignore` o licencia, para que el repositorio nazca vacío. «Create repository».
2. **Sube los archivos.** Con los comandos de la sección anterior (ahora sí, el `git remote add` y el `git push`) o con «Upload files». `index.html` tiene que quedar en la raíz del repositorio, no dentro de otra carpeta.
3. **Activa Pages.** En el repositorio: «Settings», y en la barra lateral, dentro de «Code, planning, and automation», «Pages». En «Build and deployment», elige en «Source» la opción «Deploy from a branch». En la lista de ramas, elige `main`, deja la carpeta en `/ (root)` y pulsa «Save».
4. **Espera.** GitHub dice que un cambio puede tardar hasta 10 minutos en publicarse. En la misma página de Pages aparece la dirección cuando está lista; también la pestaña «Actions» del repositorio muestra el avance.
5. **Abre tu dirección**: `https://TU-USUARIO.github.io/`. Prueba también una dirección que no existe, para ver tu `404.html`.

*Diagrama: **De la carpeta a la dirección pública.** Cinco participantes con sus líneas de vida: tu computador, el repositorio `rocio-andrade-ejemplo.github.io` en GitHub, GitHub Pages, los servidores que entregan el sitio y el navegador de una persona cualquiera. ① `git push` (o «Upload files»): los archivos llegan al repositorio, en la rama `main`. ② GitHub Pages ve el cambio y copia la rama a sus servidores; una barra a la derecha dice «hasta 10 minutos». ③ La persona escribe `https://rocio-andrade-ejemplo.github.io/`. ④ Los servidores responden por HTTPS con `index.html` y después con el CSS y las imágenes. ⑤ Una petición a una dirección que no existe recibe `404.html` con el código 404.* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-3))

Algunas cosas que conviene saber de GitHub Pages:

- **Jekyll pasa primero.** Cuando publicas desde una rama, GitHub procesa los archivos con Jekyll, un generador de sitios. Con HTML puro como el de Rocío no cambia nada: los copia tal cual. (Si un día quieres plantillas para muchas páginas, Jekyll es el tema del curso [«Sitios con Jekyll y GitHub Pages»](https://aaramirez.github.io/jekyll/temario.html).)
- **Tiene límites, generosos para una página personal.** El sitio publicado no puede pasar de 1 GB, y GitHub fija un límite flexible de 100 GB de transferencia al mes. Los archivos de la página de Rocío suman unos 95 KB (medido en `cap10_publicar/`, sin el README ni `revisar.py`).
- **No es para todo.** Las condiciones de GitHub Pages dicen que no es un alojamiento gratuito para una tienda en línea ni para un negocio que cobre por internet, y que no se debe usar para enviar contraseñas o números de tarjeta. Una página personal, un portafolio o la página de un proyecto son justo su uso.
- **Todo es público.** El repositorio también: cualquiera puede leer tus archivos. Nunca subas nada privado a la carpeta del sitio.

> **Laboratorio interactivo: El viaje de un archivo: de tu carpeta a la dirección pública**
>
> Elige cómo publicas (Git, subir en el navegador o Netlify Drop) y avanza paso a paso: en cada etapa ves dónde están los archivos de la página de Rocío y qué comando o botón los movió. Al final, un navegador simulado muestra lo que recibe la persona que escribe la dirección. Elige después un error común (la carpeta de afuera, `Index.html` con mayúscula, otro nombre de repositorio, un repositorio privado, un sitio sin reclamar) y mira en qué paso aparece y qué ve la persona.
>
> Simulado: los nombres, los pasos y los tiempos salen de la documentación de GitHub Pages y de Netlify; tu red y el momento del día cambian lo que tarda de verdad.
>
> Se usa en la página: https://aaramirez.github.io/paginas-web/10-publicar.html#10-lab-1

## Netlify: arrastrar y soltar una carpeta

**Netlify** es otro servicio que publica sitios estáticos, con un plan gratuito. Su forma más directa se llama **Netlify Drop**: abres `https://app.netlify.com/drop` y arrastras la carpeta del sitio a la zona marcada. En unos segundos tienes una dirección que termina en `.netlify.app`, con un nombre elegido al azar (después lo puedes cambiar), y servida por HTTPS.

¿Hace falta una cuenta? Aquí la documentación de Netlify es precisa, y conviene leerla con cuidado:

- **Para soltar la carpeta, no.** La propia documentación dice que Drop funciona «sin cuenta».
- **Pero sin cuenta, el sitio no es público.** Si sueltas la carpeta sin haber entrado, la dirección queda protegida con una clave temporal hasta que **reclamas** el sitio, entrando a tu cuenta o creando una gratuita.
- **Y sin reclamarlo, caduca.** Un sitio que nadie reclama expira solo. La documentación no da un plazo fijo; el blog de Netlify cuenta que en enero de 2022 la ventana para reclamar pasó de 24 horas a una hora, y que desde 2025 los sitios sin reclamar se suspenden y se borran una semana después.

En resumen: Netlify Drop es la forma más rápida de **ver** tu sitio en internet, y para **dejarlo** publicado necesitas, igual que en GitHub, una cuenta gratuita. Con la sesión abierta, sueltas la carpeta y el sitio queda en tu cuenta, sin clave temporal. (Las cuentas nuevas pueden tener activada la opción de proyectos privados por defecto; en ese caso, lo haces público desde la configuración del sitio.)

Tres detalles prácticos. Suelta la carpeta cuyo nivel superior tiene `index.html`, no la carpeta que la contiene: si no, el sitio responde «Page not found» en la raíz. Netlify también usa tu `404.html` sin configurar nada: su documentación dice que si el sitio tiene una página `404.html`, la muestra sola para cualquier dirección que no exista. Y para publicar un cambio, desde el panel del sitio vuelves a soltar la carpeta actualizada: reemplaza a la anterior, en la misma dirección.

*Diagrama: **GitHub Pages o Netlify Drop.** Una tabla de siete filas y dos columnas. Filas: cuenta (GitHub: cuenta gratuita desde el principio; Netlify: se puede soltar sin cuenta, pero queda con clave y caduca si no se reclama con una cuenta gratuita), cómo se suben los archivos (Git o «Upload files» / arrastrar la carpeta), la dirección (`TU-USUARIO.github.io` / un nombre al azar `.netlify.app`, que se puede cambiar), cuánto tarda (hasta 10 minutos / segundos), cómo se publica un cambio (`git push` / volver a soltar la carpeta), página 404 (`404.html` en la raíz, en los dos) y HTTPS (automático en los dos). Al pie: «los dos sirven los mismos archivos; tu carpeta no cambia».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-4))

## Un dominio propio y HTTPS

`rocio-andrade-ejemplo.github.io` funciona, pero es largo y lleva el nombre de GitHub. Muchas personas prefieren una dirección propia, como `rocioandrade.example` (en el curso usamos `.example`, una terminación reservada para ejemplos que no se puede comprar). Un **dominio** (*domain*) se alquila por año a un **registrador** (*registrar*), una empresa autorizada para venderlos; esa es la única parte de este capítulo que cuesta dinero. GitHub Pages y Netlify no cobran por usar tu dominio con ellos.

Conectar el dominio son dos pasos: decirle al servicio cuál es tu dominio, y decirle al mundo, en el **DNS** (*Domain Name System*, sistema de nombres de dominio), que ese dominio apunta al servicio. El DNS es la guía telefónica de internet; cómo funciona por dentro está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html). Aquí solo hace falta saber que en el panel de tu registrador se agregan **registros** (*records*), cada uno con un tipo y un valor. Con GitHub Pages, según su documentación:

| Para | Tipo de registro | Valor |
|---|---|---|
| `rocioandrade.example` (el dominio «desnudo», o *apex*) | `A` | cuatro registros: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y `185.199.111.153` |
| `www.rocioandrade.example` | `CNAME` | `rocio-andrade-ejemplo.github.io` |

Un registro `A` dice «este nombre está en esta dirección IP»; un `CNAME` dice «este nombre es un alias de este otro nombre». GitHub publica también cuatro direcciones IPv6 para registros `AAAA`, opcionales. Después, en «Settings → Pages», escribes tu dominio en «Custom domain» y pulsas «Save». Cuando publicas desde una rama, GitHub agrega a la raíz del repositorio un archivo llamado `CNAME`, sin extensión, con tu dominio adentro: es la nota con la que GitHub recuerda qué dominio sirve ese repositorio. Como ese archivo lo agrega GitHub, la próxima vez que vayas a publicar desde tu computador, trae primero ese cambio con `git pull`; si no, `git push` lo rechaza.

Dos advertencias de la documentación. Los cambios del DNS pueden tardar hasta 24 horas en verse en todo el mundo, así que no te asustes si al principio no funciona. Y GitHub recomienda **verificar** el dominio en la configuración de tu cuenta antes de conectarlo, para que nadie más pueda usarlo con su propio repositorio.

¿Y el candado? **HTTPS** (*HTTP Secure*, HTTP seguro) cifra lo que viaja entre el navegador y el servidor: nadie en el camino puede leer ni cambiar la página, ni los datos de un formulario. Para eso, el servidor necesita un **certificado** (*TLS certificate*) que pruebe que es dueño del dominio. Los dos servicios lo resuelven solos y gratis:

- En GitHub Pages, los sitios en `github.io` van por HTTPS automáticamente. Con un dominio propio bien configurado, GitHub pide el certificado a Let's Encrypt, una autoridad de certificación gratuita, y lo renueva sin que hagas nada. Marca la casilla «Enforce HTTPS» para que quien escriba `http://` sea enviado a `https://`.
- En Netlify, la dirección `.netlify.app` tiene HTTPS desde el primer momento, y con un dominio propio Netlify pide y renueva un certificado de Let's Encrypt automáticamente.

*Diagrama: **Un dominio propio, pieza por pieza.** Tres franjas. A la izquierda, «tu registrador»: el panel del DNS de `rocioandrade.example` con cuatro registros `A` hacia `185.199.108.153` a `185.199.111.153` y un `CNAME` de `www` hacia `rocio-andrade-ejemplo.github.io`. Al centro, «GitHub»: el repositorio con su archivo `CNAME` (una línea: `rocioandrade.example`) y la configuración de Pages con «Custom domain» y «Enforce HTTPS» marcada. A la derecha, «Let's Encrypt», que entrega el certificado a GitHub. Abajo, el navegador escribe `rocioandrade.example`: pregunta al DNS (①), recibe una de las cuatro IP (②), pide la página a GitHub por HTTPS con el certificado (③) y recibe `index.html` (④). Una nota: «el DNS puede tardar hasta 24 horas».* ([ver el diagrama](https://aaramirez.github.io/paginas-web/10-publicar.html#10-diagrama-5))

## Revisar antes de publicar: enlaces rotos, peso y accesibilidad

Publicar es fácil; publicar algo roto, también. Antes de cada `git push` conviene una revisión de cinco minutos:

1. **Enlaces e imágenes.** Abre cada página con doble clic y haz clic en cada enlace. En la Consola, un archivo que no carga aparece en rojo (`net::ERR_FILE_NOT_FOUND`), como en el [capítulo 2](https://aaramirez.github.io/paginas-web/02-tu-primera-pagina.html). Revisa también las mayúsculas: en tu computador `Foto.jpg` y `foto.jpg` pueden ser el mismo archivo, en el servidor no.
2. **Peso.** En la pestaña Red, con la casilla «Inhabilitar caché» (*Disable cache*) marcada, recarga y mira el total transferido abajo. Una imagen de varios megabytes es la causa más común de una página lenta; el [capítulo 5](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html) explica cómo achicarla.
3. **HTML válido.** El validador del W3C, en `validator.w3.org`, revisa el HTML gratis y sin registro. En «Validate by File Upload» subes un archivo; en «Validate by URI», la dirección ya publicada.
4. **Accesibilidad.** Lighthouse, en las herramientas del navegador, con la categoría Accesibilidad, como en el [capítulo 8](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html). Y la prueba que ninguna herramienta reemplaza: recorrer la página con el teclado.
5. **Lo personal.** ¿Cambiaste todos los datos de Rocío por los tuyos? ¿Hay algo en la carpeta que no quieres que sea público?

Si tienes Python instalado, la carpeta trae un ayudante **opcional**, `revisar.py`, que hace los pasos 1 y 2 de una vez en todas las páginas. Usa solo lo que trae Python (no instala nada) y no cambia ningún archivo: avisa de enlaces e imágenes que apuntan a un archivo que no existe, de imágenes sin `alt` y de imágenes de más de 200 KB. Si no tienes Python, sáltalo sin culpa: la lista de arriba revisa lo mismo con el navegador.

```
# Windows
python revisar.py

# macOS y Linux
python3 revisar.py
```

Así respondió en esta máquina sobre `cap10_publicar/`:

```
index.html
  peso de la página con todo lo que carga: 78,3 KB (cuenta cada formato de imagen, aunque el navegador baje uno solo)
…
4 páginas revisadas: 0 errores, 0 avisos.
```

Y así, sobre una copia con dos errores puestos a propósito (una ruta mal escrita y una imagen sin `alt`):

```
index.html
  ERROR  enlace roto: <img src="img/rocio400.jpg">
  ERROR  imagen sin alt (línea 95): img/cuentos-del-rio-600.jpg
```

Cuando termina con errores, `revisar.py` sale con un código distinto de cero, la forma estándar en que un programa avisa «algo falló». Eso permite usarlo más adelante en una revisión automática, algo que se ve en «DevOps».

### Práctica (en el navegador): Lighthouse completo sobre el sitio publicado

Vas a auditar tu sitio ya publicado con Lighthouse, en sus cuatro categorías. Si todavía no lo publicaste, usa cualquier página de este curso, que también es un sitio estático en GitHub Pages.

1. Abre tu dirección pública (por ejemplo `https://TU-USUARIO.github.io/`) en Chrome, en una ventana de incógnito, para que las extensiones no cambien el resultado.
2. Abre las herramientas (F12) y ve a la pestaña Lighthouse. Deja marcadas las cuatro categorías: Rendimiento (*Performance*), Accesibilidad (*Accessibility*), Prácticas recomendadas (*Best practices*) y SEO. Elige el dispositivo «Móvil» y pulsa «Analizar la carga de la página».
3. Anota las cuatro notas. Abre los hallazgos de cada categoría y lee los dos primeros.
4. Repite con «Computadora» y compara la nota de Rendimiento.

**Qué observar:** una página estática pequeña, con imágenes livianas y sin JavaScript, suele sacar notas altas en Rendimiento, porque no hay nada que esperar; las imágenes con `width` y `height` evitan que la página salte mientras carga. Si Accesibilidad perdió puntos, el hallazgo te dice qué elemento lo causó. En SEO, es probable que Lighthouse avise que falta la `meta description`: es lo primero que agrega el capítulo siguiente. La nota de Rendimiento cambia de una corrida a otra y entre «Móvil» y «Computadora», porque Lighthouse simula una conexión y un procesador más lentos para el móvil; qué mide exactamente (las Core Web Vitals) está en el capítulo de [rendimiento de «Frontend»](https://aaramirez.github.io/frontend/10-rendimiento.html).

### Práctica (en la terminal): Los encabezados de la respuesta en la dirección pública

Vas a pedir solo los encabezados de una página publicada en GitHub Pages, primero con `https` y después con `http`, y a compararlos con lo que muestra la pestaña Red. Usa tu dirección; si todavía no publicaste, usa la de este curso, como en el ejemplo.

```
# Windows (PowerShell)
curl.exe -I https://aaramirez.github.io/paginas-web/
curl.exe -I http://aaramirez.github.io/paginas-web/
curl.exe -I https://aaramirez.github.io/paginas-web/no-existe.html

# macOS y Linux
curl -I https://aaramirez.github.io/paginas-web/
curl -I http://aaramirez.github.io/paginas-web/
curl -I https://aaramirez.github.io/paginas-web/no-existe.html
```

1. En la primera respuesta, busca el código de estado (la primera línea), `Server`, `Content-Type`, `Cache-Control` y `Last-Modified`.
2. En la segunda, busca el código y `Location`.
3. En la tercera, solo el código.
4. Ahora abre la misma dirección en Chrome con la pestaña Red abierta, haz clic en el documento y compara sus encabezados de respuesta con los de `curl`. Mira también la columna «Protocolo» (*Protocol*): si no la ves, haz clic derecho en los títulos de las columnas y actívala.

**Qué observar:** en esta máquina, la primera respuesta empezó con `HTTP/1.1 200 OK` y trajo `Server: GitHub.com`, `Content-Type: text/html; charset=utf-8` y `Cache-Control: max-age=600`: el navegador puede guardar la página 600 segundos (10 minutos) sin volver a pedirla, una razón más por la que un cambio tarda un poco en verse. La segunda respondió `HTTP/1.1 301 Moved Permanently` con `Location: https://aaramirez.github.io/paginas-web/`: GitHub manda a HTTPS a quien llega por `http://`. La tercera, `HTTP/1.1 404 Not Found`. En Chrome, el protocolo suele decir `h2` o `h3` (versiones más nuevas de HTTP que `curl` no siempre usa) y aparecen encabezados que `curl -I` no muestra igual. Las fechas, los identificadores y los nombres de los servidores intermedios cambian en cada consulta. Qué significa cada encabezado, a fondo, está en [HTTP a fondo](https://aaramirez.github.io/backend/02-http-a-fondo.html).

## Dar de alta el sitio en los buscadores: lo ve el capítulo siguiente

Tu página ya tiene dirección, pero eso no significa que Google la conozca. Los buscadores descubren páginas siguiendo enlaces desde otras páginas que ya conocen, y una página recién publicada, que nadie enlaza, puede tardar en aparecer. Hay una forma de avisarles directamente, con Google Search Console, y unas etiquetas en el `head` que deciden cómo se ve tu página en un resultado de búsqueda y cuando alguien la comparte en un chat. Todo eso es el [capítulo 11](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html), y por eso lo dejamos para después de publicar: casi todas sus herramientas necesitan una dirección pública para probar.

> **En la práctica.** El curso que estás leyendo es un sitio estático publicado en GitHub Pages, con el mismo mecanismo de este capítulo. Un programa arma los archivos HTML de cada capítulo en una carpeta, la carpeta es un repositorio de Git, y cada publicación es un `git push` a un repositorio con GitHub Pages activado. Lo comprobaste en la práctica: `Server: GitHub.com`. Los equipos que publican documentación, blogs técnicos o la página de un proyecto de código abierto trabajan así a diario, con GitHub Pages, Netlify, Cloudflare Pages u otros servicios parecidos. Cuando el sitio crece, lo que cambia es cómo se generan los archivos (con plantillas, como Jekyll), no cómo se publican.

## Lo que te llevas

**Publicar pronto y seguido: un sitio estático no necesita servidor propio.** Una página estática son archivos listos que un servidor de archivos entrega tal cual: la ruta del URL es la ruta en la carpeta, `index.html` es la página de cada carpeta y `404.html` responde cuando algo no existe, con rutas desde la raíz. Con Git, cinco comandos suben la carpeta a GitHub la primera vez (`git init`, `git add`, `git commit`, `git remote add`, `git push`) y tres publican cada cambio. GitHub Pages publica gratis un repositorio público llamado `TU-USUARIO.github.io` desde la rama `main`, en hasta 10 minutos y con HTTPS. Netlify Drop publica en segundos arrastrando la carpeta; sin cuenta el sitio queda con clave y caduca, así que para dejarlo hace falta reclamarlo con una cuenta gratuita. Un dominio propio es lo único que cuesta: se conecta con registros `A` y `CNAME` en el DNS, y el certificado de HTTPS llega solo. Y antes de cada publicación, cinco minutos de revisión: enlaces, peso, HTML válido, accesibilidad y datos personales. En el capítulo siguiente, que Google encuentre tu página y que se vea bien cuando alguien la comparte.

## Pruébate

### Pruébate

- **¿Por qué una página como la de Rocío se puede publicar gratis y una tienda en línea no?**
  Respuesta: Porque es estática: el servidor solo entrega archivos que ya existen, iguales para todos, y eso es barato. Una tienda necesita un programa que corra en el servidor y una base de datos, y las condiciones de GitHub Pages además excluyen las tiendas y los negocios que cobran en línea.
- **¿Qué archivo entrega el servidor cuando alguien escribe `https://rocio-andrade-ejemplo.github.io/` sin nada más?**
  Respuesta: El `index.html` de la raíz del repositorio. Si no existe, responde con un 404.
- **¿Por qué `404.html` usa `/css/estilos.css` y no `css/estilos.css`, y qué pasa si la abres con doble clic?**
  Respuesta: Porque el servidor la entrega en cualquier dirección que no existe, también dentro de carpetas, y una ruta relativa buscaría los estilos en el lugar equivocado; la barra inicial la hace partir de la raíz del sitio. Con doble clic, la raíz es la del disco, así que se ve sin estilo.
- **¿Qué hace cada uno de estos comandos: `git add .`, `git commit -m "…"` y `git push`?**
  Respuesta: `git add .` prepara todos los archivos de la carpeta para la próxima foto; `git commit` guarda la foto con su nota en el historial de tu computador; `git push` envía las fotos nuevas al repositorio en GitHub.
- **Creaste un repositorio llamado `mi-pagina` y activaste Pages. ¿En qué dirección queda el sitio?**
  Respuesta: En `https://TU-USUARIO.github.io/mi-pagina/`, porque es un sitio de proyecto. Para la dirección corta, el repositorio tiene que llamarse `TU-USUARIO.github.io`.
- **Soltaste tu carpeta en Netlify Drop sin entrar a ninguna cuenta. ¿Tu sitio ya es público y para siempre?**
  Respuesta: No. Queda protegido con una clave temporal hasta que lo reclamas con una cuenta (puede ser gratuita), y si nadie lo reclama, caduca.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre los registros DNS `A`, `AAAA`, `CNAME` y `ALIAS`, y por qué muchos registradores no dejan poner un `CNAME` en el dominio desnudo?
   Pista: busca «CNAME at apex».
2. ¿Qué es una CDN (*Content Delivery Network*) y por qué los servicios de sitios estáticos copian los archivos a servidores de varios países?
   Pista: busca «qué es una CDN».
3. ¿Qué es Let's Encrypt, quién lo creó y por qué sus certificados duran solo unos meses?
   Pista: busca la sección «How It Works» del sitio de Let's Encrypt.
4. ¿Qué es una toma de control de subdominio (*subdomain takeover*) y por qué GitHub recomienda verificar el dominio antes de conectarlo?
   Pista: busca «verifying your custom domain GitHub Pages».
5. ¿Qué es el archivo `.nojekyll` y en qué casos un sitio de HTML puro lo necesita en GitHub Pages?
   Pista: busca qué hace Jekyll con las carpetas que empiezan con guion bajo.
6. ¿Qué es un generador de sitios estáticos (Jekyll, Hugo, Eleventy, Astro) y qué problema resuelve cuando un sitio tiene cientos de páginas?

## Para saber más

### Para saber más

- [Inicio rápido para GitHub Pages](https://docs.github.com/es/pages/quickstart) · la guía oficial para publicar tu primer sitio, en español
- [Administrar un dominio personalizado para tu sitio de GitHub Pages](https://docs.github.com/es/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) · los registros DNS, el archivo CNAME y la verificación, en español
- [Proteger tu sitio de GitHub Pages con HTTPS](https://docs.github.com/es/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) · cuándo es automático y qué hace «Enforce HTTPS», en español
- [Get started with Drop](https://docs.netlify.com/start/get-started-with-drop/) · la documentación de Netlify Drop: sin cuenta, la clave temporal y cómo reclamar el sitio, en inglés
- [Thirteen years of Netlify Drop](https://www.netlify.com/blog/thirteen-years-of-netlify-drop/) · la historia de Drop y de cómo cambió la ventana para reclamar un sitio, en inglés
- [Instalar Git](https://git-scm.com/downloads) · los instaladores oficiales para Windows, macOS y Linux
