# Explorando el ejemplo.

## Conceptos básicos.

Como introducción a las __tecnologías web para escritorio__ y su uso específico para programas que utilicen las posibilidades de las FPGA, se estudiará este sencillo ejemplo de [_Obijuan_](https://github.com/FPGAwars/InBit).

Las **tecnologías web para escritorio** intentan aprovechar la potencialidad de todo el código escrito para aplicaciones web, es decir, código escrito (fundamentalmente mediante la terna HTML+CSS+JavaScript) y preparado para ser interpretado por un explorador web (el conocido como _"navegador de Internet"_).

Para ejecutar este código en un **ambiente de escritorio** se utiliza lo que se conoce como un **_Framework de JavaScript_**. Este programa se encarga de interpretar las acciones necesarias fuera del explorador web y llevarlas al escritorio como un programa ejecutable más.

Al aprovechar las tecnologías web en el escritorio se obtiene, de forma casi inmediata, la portabilidad entre distintas plataformas.

Este _Framework_ separará lo que se conoce como _Frontend_ (lo que se muestra al usuario e interacciona con él, el cliente) del _Backend_ (la parte del programa que accede y modifica los datos, la parte del servidor).

El _Frontend_ está por tanto más asociado al código en HTML+CSS y el _Backend_ está más asociado al código en _JavaScript_.

Este ejemplo usa el _Framework de JavaScript_ libre conocido como [Electron](https://en.wikipedia.org/wiki/Electron_(software_framework)). La elección de este _Framework_ para el ejemplo que se explora, según indica _Obijuan_, es por dos motivos: es _libre_ y lo utiliza el editor de texto [_Atom_](https://es.wikipedia.org/wiki/Atom_(editor_de_textos)) en el desarrollo de su propio código.

Electron utiliza como _backend_ para interpretar el código _JavaScript_ el entorno de ejecución conocido como [**_Nodejs_**](https://es.wikipedia.org/wiki/Node.js) y como _frontend_ para interpretar HTML+CSS, [**_Chromium_**](https://es.wikipedia.org/wiki/Chromium_(navegador)).

**_Electron_** es, en resumidas cuentas, un programa más en nuestro sistema operativo que, al ejecutarlo, toma una serie de ficheros escritos con el formato de una página web y los interpreta generando una aplicación en nuestro escritorio.

Así, una aplicación que utilice _Electron_ debe disponer de una estructura básica y mínima de ficheros que definan el comportamiento de la misma. Estos son:

+ **package.json** - _Metadatos_ de la aplicación (dependencias, versiones,... etc.).
+ **main.js** - Código principal del _backend_.
+ **index.html** - Código principal del _frontend_.

> **A investigar:** ¿Existen otras opciones libres de _Framework de JavaScript_ similares a _Electron_?

### Entendiendo el binomio _Nodejs_+_npm_.
Como se ha dicho, el _Framework de JavaScript_ **_Nodejs_** se encarga de ejecutar el código _JavaScript_ en el lado del servidor (_backend local_ en el caso de nuestro escritorio), pero le debemos proporcionar el código que debe ejecutar. Para no empezar de cero se suelen utilizar bibliotecas de código ya generado para la web,  para localizar este código y sus dependencias están los manejadores o gestores de paquetes.

Eso es simplemte [_npm_](https://en.wikipedia.org/wiki/Npm_(software)) un **gestor de paquetes** de _JavaScript_. El binomio tan íntimo que se establece entre ambos programas se debe a que es el gestor por defecto de _Nodejs_, pero existen otras alternativas a este gestor de paquetes de _JavaScript_. Entre estos programas alternativos están: ied, pnpm, npm_install, npmd, yarn...

Explorando las posibilidades del ejemplo más adelante probaremos otro de estos gestores, [**yarn**](https://yarnpkg.com/lang/en/) y veremos que es tan sencillo de utilizar como el gestor que viene por defecto con _Nodejs_.

Estos gestores utilizan la información detallada en los metadatos de la aplicación (**package.json**) y mantienen los paquetes y sus dependencias necesarias para ejecutar el código de la aplicación.

## Reproduciendo el ejemplo.
Para reproducir el ejemplo e investigar al mismo tiempo sobre el mismo, se utilizará un entorno de escritorio **_GNU/Linux_** con distribución **_Debian_**.

Lo primero que se debe hacer es descargarse la estructura básica y el conjunto de ficheros que componen el [ejemplo](https://github.com/FPGAwars/InBit.git) de _Obijuan_ desde su cuenta de _Github_. Para ello lo más cómodo quizás sea utilizar el programa _git_ desde consola y clonar el proyecto:

```bash
git clone https://github.com/FPGAwars/InBit.git
```

O bien, descargar una copia en formato _zip_ y descomprimirla. Al
clonar o descomprimir la copia descargada, aparecerá la siguiente estructura de ficheros y carpetas:

```
    InBit
    |-- circuits
    |   `-- dtr-leds.ice              (Fichero para programar la FPGA con 'icestudio'.)
    |
    |-- wiki
    |   `-- v0.1
    |       |-- dtr-leds-circuit.png  (Imágenes para la documentación.)
    |       `-- inbit-animation-01.gif
    |
    |-- LICENSE                       (Licencia y documentación del proyecto.)
    |-- README.md
    |-- Readme.md
    |
    |-- package.json                  (Fichero con los metadatos.)
    |
    |-- main.js                       (Ficheros de código de la aplicación.)
    |-- renderer.js
    |
    |-- index.html                    (Ficheros para la representación gráfica.)
    |-- style.css
    `-- switches.svg
 ```

Como se vé se sigue la estructura básica indicada anteriormente para una aplicación que usa _Electron_ con algunos ficheros de apoyo e imágenes para la documentación.

Antes de instalar nada se puede comprobar la estructura de los metadatos en el fichero **_package.json_**, puesto que es un fichero de texto que se puede abrir con cualquier editor. Tiene un aspecto como este:

```json
      "name": "ejemplo",
      "version": "0.1.0",
      "description": "Test",
      "main": "main.js",
      "scripts": {
        "start": "electron .",
        "install": "electron-rebuild"
      },
      "devDependencies": {
        "electron": "^1.4.1",
        "electron-rebuild": "^1.4.0"
      },
      "dependencies": {
        "serialport": "^4.0.7"
      }
```

Donde se define el **_archivo principal_** que tomará _Nodejs_ (_main.js_) para ejecutar en primer lugar, un apartado de **_scripts_** que serán órdenes que se ejecutarán mediante el gestor de paquetes y las **_dependencias_** necesarias de la aplicación.

Una vez localizado el código se debe instalar los programas necesarios para ejecutar dicho código, el principal en nuestro caso será el _backend_ (_Nodejs_) y el _gestor de paquetes_ que gestionará todo el código necesario de dependencias. Para las primeras pruebas se instalará el _npm_.

Todo esto desde _Debian_ puede hacerse con un único comando:

```bash
$ sudo apt-get install nodejs
```
Una vez instalado, desde el subdirectorio **_InBit_**,se utiliza los _scripts_ contenidos en el fichero **_package.json_**, ejecutando el siguiente comando:
```bash
$ npm install
```
Esto hará que se intente ejecutar el comando _"electron-rebuild"_, al no encontrarlo buscará las dependencias y las descargará (las de la versión mayor de 1.4.0), una vez descargadas se puede comprobar que se encuentran todos los paquetes en un nuevo subdirectorio llamadado **node_modules**, en él se encontrará todo el código necesario (incluido el binario _electron_ para nuestra plataforma) para ejecutar el ejemplo.

Una vez con todos los paquetes necesarios descargados, se utiliza de nuevo el gestor para ejecutar el _script_ **_"start"_**.

```bash
$ npm start
```

Como podemos ver en el fichero **_packages.json_**, el _script_ únicamente llama al ejecutable _"electron"_ dándole el directorio actual como estructura de ficheros básica.

Si localizamos el ejecutable esto mismo se podría hacer sin necesidad del gestor de paquetes. En _Debian_ desde consola:

```bash
$ node_modules/electron/dist/electron .
```
Como curiosidad, si no se incluye el punto final, _Electron_, al no especificar un directorio con la estructura que espera, nos responde con una aplicación de bienvenida.

## Probando _yarn_ como gestor de paquetes.
[**_Yarn_**](https://yarnpkg.com/lang/en/https://yarnpkg.com/lang/en/) es un gestor de paquetes más rápido, más seguro y confiable manejando las dependencias.

Para instalarlo en _Debian_ únicamente hay que añadir la fuente:
```bash
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key
$ add - echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
```
Actualizar e instalar:
```bash
$ sudo apt-get update && sudo apt-get install yarn
```
> Para otras instalaciones en otras distribuciones o plataformas comprobar la [página de instalación](https://yarnpkg.com/en/docs/install) de Yarn.

**_Yarn_** utiliza el mismo fichero **_packages.json_** como metadatos, con lo que su uso es exactamente el mismo que el que se usa con **_npm_**. Si se desea probar basta con borrar por completo el subdirectorio **node_modules** y utilizar el mismo _script_ para la instalación:

```bash
$ yarn install
```
Tras la descarga de los paquetes nos encontraremos con el mismo subdirectorio **node_modules** y un nuevo fichero (_yarn.lock_) que, como parte de la fiabilidad, nos asegura el uso de las mismas dependencias y sus versiones entre distintos desarrolladores.

Para lanzar la aplicación, al igual que antes, desde línea de comandos:

```bash
$ yarn start
```
## _Hackeando_ el ejemplo.
Empezamos por el fichero del cliente, el frontend, la GUI del usuario, más concretamente el fichero **_index.html_**. Es un fichero HTML simple, donde en la cabecera se define el conjunto de caracteres, el título que aparecerá en la aplicación y el fichero CSS de estilo.

```HTML
  <head>
    <meta charset="UTF-8">
    <title>INBIT</title>
    <link rel="stylesheet" type="text/css" href="style.css">
  </head>
```
Y en el cuerpo un _"checkbox"_ y un _script_ en el lado del cliente que se encargará de comunicarse con el puerto serie local (_render,js_):

```HTML
  <body>
      <div id="zonaDTR">
         <input type="checkbox" id="DTR" checked=true/>
         <label for="DTR" id="dtrlabel"><span></span></label>
      </div>
      <script> require('./renderer.js') </script>
  </body>
```
En el fichero de estilos (_style.css_) es donde se decidirá como se muestra este _"checkbox"_ según su estado.

```CSS
input[type="checkbox"] + label span {
    display:inline-block;
    width:82px;
    height:130px;
    margin:1px 4px 0 0;
    vertical-align:middle;
    background:url(switches.svg) left top no-repeat;
    cursor:pointer;
}

input[type="checkbox"]:checked + label span {
    background:url(switches.svg) -90px top no-repeat;
}
```
Si el _"checkbox"_ se encuentra _"checked"_, se desplazará la imagen de background 90 píxeles a la izquierda para mostrar la segunda parte de la imagen, dando la sensación de animación en el interruptor (en mi caso con 89 píxeles funcionaba mejor).

Y finalmente el fichero **_main.js_** donde se define el comportamiento de la aplicación.

Fundamentalmente se encarga de utilizar el paquete _"electron"_ para crear la ventana y cargar la GUI con la que interactuar, ya que la animación se deja a la hoja de estilos y la comunicación con el puerto serie se encuentra en el código _JavaScript_ del lado del cliente (**_renderer.js_**).

```javascript
  // Create the browser window.
  mainWindow = new BrowserWindow({
        width: 200, height: 250,
        resizable: false
  })

  // and load the index.html of the app.
  mainWindow.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),
    protocol: 'file:',
    slashes: true
  }))
```

Para terminar de hacer experimentos con la GUI del ejemplo podemos activar las herramientas de desarrollo de **_Chromium_**.

Para ello se descomentará la línea 20 del ejemplo

```javascript
  // Open the DevTools.
  mainWindow.webContents.openDevTools()
```
Y se le dirá a la ventana de la aplicación que puede modificar su tamaño, cambiando en la línea 9 el _"realizable"_ por _"true"_.

```javascript
  // Create the browser window.
  mainWindow = new BrowserWindow({
        width: 200, height: 250,
        resizable: true
  })
```

De esta forma se podrán hacer cambios en tiempo real sobre la GUI de nuestra aplicación web de escritorio.
