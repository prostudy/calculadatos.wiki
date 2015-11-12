<img src="http://calculadatos.getsir.mx/descargas/images/logo.png" width="35%">
<hr>
##Manual para el desarrollador

##Tabla de contenidos
* [Manual para el desarrollador](#manual)
* [Probar el proyecto por medio de un navegador web](#web)
* [Probar el proyecto utilizando Xcode (plataforma iOS)](#ios)

<hr>
<a name="manual" />
El **manual completo para el  desarrollador** está disponible en la página oficial:
<a href="http://calculadatos.getsir.mx/descargas/ManualdelDesarrollador.pdf"target="_blank">Manual para el desarrollador.</a>


<a name="web" />
##Configuración avanzada
####Probar el proyecto por medio de un navegador web.
Antes de poder probar el proyecto es necesario configurar el ambiente de trabajo, para lo cual se necesitará instalar algunos paquetes.

Nota: Se considera que el ambiente de trabajo será un sistema operativo Mac OS X. Sin embargo, también puede ejecutarse esta guía sobre sistemas operativos Windows.

1.- **Instalar Node JS**.-  Ingresar a la página oficial de [Node JS] (https://nodejs.org/en/) y descargar la versión estable.

2.- **Instalar cordova y ionic framework**.- Utilizando una Terminal ejecutar el siguiente comando:

> ` $ npm install -g cordova ionic `

> Se deben tener permisos de administrador para instalar estos paquetes.
Para mayor información consultar la página oficial de Ionic Framework http://ionicframework.com/getting-started/

3.- **Clonar** el repositorio privado en donde se encuentra el proyecto o en su defecto descargar el [zip con los archivos] (https://github.com/prostudy/calculadatos/archive/master.zip).
>  `$ git clone https://github.com/prostudy/calculadatos.git `

4.- Ingresar por medio de una Terminal al directorio en donde han sido extraídos los archivos de la aplicación, por ejemplo:
>  `$/A/X/x/h/>cd CalculaDatos `

>  `$/A/X/x/h/CalculaDatos> `

5.- **Ejecutar** el comando *ionic serve* para lanzar la aplicación en modo web:
>  `$/A/X/x/h/CalculaDatos> ionic serve`

>Hay que esperar a que la aplicación sea ejecutada en un navegador automáticamente.

>Disminuir el tamaño de la pantalla del navegador para simular el tamaño de pantalla de un dispositivo móvil.

>Si se cuenta con las herramientas de desarrollador, como las que se integran en el navegador Chrome, se puede emular un dispositivo móvil como se muestra en la siguiente pantalla.

<img src="http://calculadatos.getsir.mx/descargas/images/appweb.png"/>

<hr>
<a name="ios" />
####Probar el proyecto utilizando Xcode (plataforma iOS)
1.- Descargar el archivo zip que contiene todos los [archivos del proyecto Xcode.](http://calculadatos.getsir.mx/descargas/ios.zip)

2.- Extraer el contenido de la carpeta y abrir el archivo principal CalculaDatos.xcodeproj del proyecto utilizando el entorno de desarrollo Xcode:

<img src="http://calculadatos.getsir.mx/descargas/images/xcodeapp.png" width="35%"/>

3.- Ejecutar el proyecto sobre un simulador iPhone 4 (8.1) o superior.

<img src="http://calculadatos.getsir.mx/descargas/images/runxcode.png" width="35%"/>

<img src="http://calculadatos.getsir.mx/descargas/images/runios.png" width="30%"/>

<hr>

### Enlaces de referencia:

* <a href="http://ionicframework.com/" target="_blank">Página inicial de Ionic</a>
* <a href="https://ccoenraets.github.io/ionic-tutorial/index.html" target="_blank">Ionic Framework Tutorial</a>
* <a href="https://nodejs.org/en/" target="_blank">Página oficial de node js</a>
* <a href="http://ionicframework.com/docs/guide/installation.html" target="_blank">Instalando Ionic y sus dependencias</a>
* <a href="http://ionicframework.com/docs/guide/starting.html" target="_blank">Starting your app</a>
* <a href="http://learn.ionicframework.com/videos/windows-android/" target="_blank">Installing Cordova and the Android SDK on Windows 7 and 8
</a>
* <a href="http://digitaldrummerj.me/Ionic-Setup-Windows/" target="_blank">IONIC - HOW TO SETUP ON WINDOWS</a>
* <a href="https://developer.android.com/design/index.html" target="_blank">Design | Android Developers</a>
* <a href="https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/" target="_blank">iOS Human Interface Guidelines </a>