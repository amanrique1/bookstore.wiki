# ¿Cómo ejecutar el Book?

Para ejecutar el ejemplo, debe clonar el repositorio en su computador. Recomendamos utilizar Visual Studio Code para ver y editar los archivos.

Abra la ventana de comandos o el terminal y diríjase al directorio donde desea clonar la aplicación.

Una vez allí, ejecute el siguiente comando:

`git clone https://github.com/TiCSw/frontstepbystep.git`

Una vez haya terminado de clonar el repositorio, abra el proyecto en Visual Studio Code y active la consola `Ver -> Terminal`.

|![VisualStudioCode1.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/VisualStudioCode1.png)|
|:---:|
|Figura 1: activación del Terminal en Visual Studio Code |

Una vez allí, desde el terminal ejecute el siguiente comando:

`npm install`

Esto instalará todos los paquetes necesarios para el proyecto en la carpeta `node_modules`.

# Releases

**Importante:** el repositorio contiene actualmente dos versiones del paso 1 (paso-1a y paso-1b). Al clonar el repositorio, el código descargado es el del paso-1b. Para comenzar el tutorial, usted debe hacer un `checkout` del `release` del `paso-1a`

Para comenzar, desde el Terminal en Visual Studio Code ejecute el siguiente comando:

`git checkout -f paso-1a`

El terminal de Visual Studio Code no reconoce por defecto los comando ng, debe ejecutar primero:

`npm link @angular/cli` 

Instale las dependencias del front:

`npm install` 

Finalmente, para ejecutar la aplicación ejecute el siguiente comando:

`ng serve`

|![ngservevisual.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ngserve.png)|
|:---:|
|Figura 2: ng serve en Visual Studio Code |

La aplicación será desplegada en `localhost:4200`. Acceda desde su navegador a esa dirección y verá el BookStore.

|![BookStore.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookStore.png)|
|:---:|
|Figura 3: BookStore |



