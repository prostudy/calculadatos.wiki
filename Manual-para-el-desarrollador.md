<img src="http://calculadatos.getsir.mx/descargas/images/logo.png" width="35%">
<hr>
##Manual para el desarrollador

##Tabla de contenidos
* [Descargar Manual para el desarrollador.](#manual)
* [Ejecutar y validar el funcionamiento del proyecto.](#config)
* [Agregar las plataformas Android e iOS.](#android)
* [Probar sobre dispositivos iOS](#devices)
* [Enlaces de ayuda](#help)

<hr>
<a name="manual" />
##Descargar Manual para el desarrollador
El **manual completo para el  desarrollador** está disponible en la página oficial:
<a href="http://calculadatos.getsir.mx/descargas/ManualdelDesarrollador.pdf"target="_blank">Manual para el desarrollador.</a>
En este documento se tienen las siguientes secciones:
* Introducción	
* Arquitecta de la aplicación.
* Relación entre las vistas, controladores y servicios.
* Inventario de pantallas (Screenshots).
* Listado de archivos y pantallas relacionadas.
* Estructura de archivos del proyecto.
* Detalle de los archivos con sus pantallas y funcionalidades.
* DESCRIPCIÓN DE LA SECCIÓN DE LA CALCULADORA.
* DESCRIPCIÓN DE LA SECCIÓN DE LOS RETOS.
* DESCRIPCIÓN DE LA SECCIÓN DE DEFINICIONES.	
* DESCRIPCIÓN DE LA SECCIÓN DE CONFIGURACIÓN.	
* Estructura de las tablas SQLite.




<a name="config" />
##Ejecutar y validar el funcionamiento del proyecto.
A continuación se describen de manera detallada, los pasos para probar la aplicación configurando el ambiente de trabajo para desarrollo.

Empezaremos describiendo los pasos para descargar los archivos y probando el proyecto vía web.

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

<img src="http://calculadatos.getsir.mx/descargas/images/appweb.png" width="50%"/>

>  `ionic $ q`

Para detener la aplicación en modo web se debe escribir la letra **q** y presionar **Enter**:
<img src="http://calculadatos.getsir.mx/descargas/images/stopserve.png"/>

<a name="android"/>
##Agregar las plataformas Android e iOS
Una vez que se han descargado los archivos del repositorio, se generan los archivos para cada plataforma.

6.- Agregar al proyecto la plataforma Android, para ello se ejecuta **ionic platform add android**. 
> ` $/A/X/x/h/CalculaDatos>ionic platform add android `
<img src="http://calculadatos.getsir.mx/descargas/images/addplatformAdnroid.png"/>

7.- Generar los iconos y el splash **ionic resources --icon**:
> ` $/A/X/x/h/CalculaDatos>ionic resources --icon `<br>
<img src="http://calculadatos.getsir.mx/descargas/images/icongenerator.png"/>

> ` $/A/X/x/h/CalculaDatos>ionic resources --splash ` <br>
<img src="http://calculadatos.getsir.mx/descargas/images/splashgenerator.png"/><br>

8.- Ahora se construye el proyecto para Android: 
> ` $/A/X/x/h/CalculaDatos>ionic build android `
<img src="http://calculadatos.getsir.mx/descargas/images/buildAndroid.png"/><br>

En este momento se generan los archivos necesarios para publicar nuestra aplicación para plataformas Android:
<img src="http://calculadatos.getsir.mx/descargas/images/androidFiles.png"/><br>

Se puede instalar el archivo apk generado, el cual se puede transferir por medio de USB.

Ingresar a la Configuración del dispositivo y en la parte de seguridad  permitir la instalación de aplicaciones que no son de la tienda de aplicaciones, habilitar la opción de Orígenes desconocidos, como se muestra en la siguiente imagen:

<img src="http://calculadatos.getsir.mx/descargas/images/origenesDesconocidos.png" width="20%"/>

Por último, instalar:

<img src="http://calculadatos.getsir.mx/descargas/images/install1.png" width="20%"/>
<img src="http://calculadatos.getsir.mx/descargas/images/install2.png" width="20%"/>
<img src="http://calculadatos.getsir.mx/descargas/images/install3.png" width="20%"/>


9.- Para plataformas iOS se agrega y se construye el proyecto con los siguientes comandos **ionic platform add ios**. 
> ` $/A/X/x/h/CalculaDatos>ionic platform add ios `

> ` $/A/X/x/h/CalculaDatos>ionic build ios `

En este punto se generan los archivos necesarios para publicar nuestra aplicación para plataformas iOS:

<img src="http://calculadatos.getsir.mx/descargas/images/xcodeapp.png" width="35%"/>

Se puede ejecutar el proyecto sobre un simulador iPhone 6 (8.1) o superior.

<img src="http://calculadatos.getsir.mx/descargas/images/runxcode.png" width="35%"/>

<img src="http://calculadatos.getsir.mx/descargas/images/runios.png" width="30%"/>

<hr>

<a name="devices"/>
###Probar sobre dispositivos iOS
Para poder probar sobre dispositivos físicos  iOS (Iphone) se debe crear el respectivo **developer provisioning profile** en Apple developer portal.

#####Referencias
> http://ionicframework.com/docs/cli/run.html

> http://ionicframework.com/docs/guide/testing.html

> http://junerockwell.com/how-to-run-ionic-on-real-devices/

##Versiones de sistemas operativos soportadas
Ionic framework soporta desde iOS 6+, and Android 4.0+. sin embargo debido a la gran cantidad de dispositivos Android, es posible que en algunos no llegue a funcionar al 100%.

Para más información consultar [Documentación de Ionic Framework](http://ionicframework.com/docs/guide/installation.html)


<a name="help"/>
### Enlaces de ayuda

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