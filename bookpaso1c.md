# Book - paso 1c

Esta tercera iteracion del `paso-1` del BookStore presenta varios cambios:

* La introducción de la base de datos
* El manejo de `logs`
* El envío de errores desde el API REST
* El manejo de errores en el front

## Checkout del paso 1c

Comience por realizar el checkout del `paso-1c` tanto del front.

Para ello, abra el directorio del proyecto del [front](https://github.com/Uniandes-isis2603/frontstepbystep) en Visual Studio Code, y desde el terminal integrado ejecute el siguiente comando:

`git checkout -f paso-1c`

Actualice la instalación de paquetes con:

`npm install`

Si ejecuta el comando `ng serve` e ingresa a `localhost:4200` con el `back` apagado, verá que la aplicación muestra un mensaje de error:

|![book1c-backapagado](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-backapagado.png)|
|:---:|
|Figura 1: ejecución del front con el back apagado |

Luego realice el checkout del back. 

Para ello, abra el directorio del proyecto del [back](https://github.com/Uniandes-isis2603/node_backstepbystep) en Visual Studio Code, y desde el terminal integrado ejecute el siguiente comando:

`git checkout -f paso-1c`

Actualice la instalación de paquetes con:

`npm install`

**No corra aún el back. Primero es necesario configurar la base de datos `mysql` del proyecto.**

## Configuración de MySQL

La máquina virtual no tiene instalado MySQL. Usted deberá realizar la instalación.

Primero deberá instalar Visual C++ 2015. Descárguelo aquí: [https://www.microsoft.com/en-us/download/details.aspx?id=48145](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

|![book1c-visualc++](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-visualc%2B%2B.png)|
|:---:|
|Figura 2: descarga de Visual C++ 2015 |

Descargue el archivo `vc_redist.x64.exe`.

|![book1c-visualins](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-visualins.png)|
|:---:|
|Figura 3: selección descarga de Visual C++ 2015 |

Ejecute el instalador y siga las instrucciones.

Para instalar MySQL Server y MySQL Workbench, primero deberá instalar MySQL Installer aquí: [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/). Para hacer la descarga deberá crear una cuenta en Oracle.

Descargue el instalador y ejecútelo.

Al abrirlo, haga click en `add`:

|![book1c-mysqlinsadd](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlinsadd.png)|
|:---:|
|Figura 4: seleccione add para realizar las instalaciones |

Luego, seleccione la opción `custom`:

|![book1c-mysqlinscustom](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlcustom.png)|
|:---:|
|Figura 5: instalación custom de productos Oracle |

Seleccione `MySQL Server` y `MySQL Workbench` de la lista:

|![book1c-mysqlselect](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlselect.png)|
|:---:|
|Figura 5: selección de los programas a instalar |

Siga los pasos hasta que se instalen los productos:

|![book1c-mysqinstallfin](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlinstallfin.png)|
|:---:|
|Figura 6: productos instalados |

El instalador le dirá que puede configurar MySQL Server:

|![book1c-mysqconfigure](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqconfigure.png)|
|:---:|
|Figura 7: configuración de MySQL Server |

No cambie las opciones seleccionadas por defecto para las primeras dos secciones:

|![book1c-mysqgrouprep](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqgrouprep.png)|
|:---:|
|Figura 8: opción "Group replication" |

|![book1c-mysqtypenet](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqtypenet.png)|
|:---:|
|Figura 9: opción "Type and Networking" |

**Para la opción "Authentication method" CAMBIE la opción seleccionada a "Use Legacy Authentication Method"**

|![book1c-mysqauthmet](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqauthmet.png)|
|:---:|
|Figura 9: opción "Authentication method" |

Para efectos de simplicidad, en "Accounts and Roles" configure la contraseña como `admin`

|![book1c-mysqaccounts](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlaccounts.png)|
|:---:|
|Figura 10: opción "Accounts and Roles" |

Haga click en next hasta que le pida ejecutar la configuración y ejecútela. Al final debería ver esto:

|![book1c-mysqserverfin](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlserverfin.png)|
|:---:|
|Figura 11: configuración de MySQL Server finalizada |

Haga click en Finish y en Next. Al final se abrirá MySQL Workbench.

|![book1c-mysqlworkbench1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlworkbench1.png)|
|:---:|
|Figura 12: MySQL Workbench |

Cree una nueva conexión, lo único que debe asignar es el nombre (no importa cuál elija)

|![book1c-mysqlwbcon](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-mysqlwbcon.png)|
|:---:|
|Figura 13: creación de una conexión en MySQL Workbench |

Haga click en la conexión que acaba de crear, ingrese la contraseña `admin` y conéctese:

|![book1c-con](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-wbcon.png)|
|:---:|
|Figura 14: conexión entablada MySQL Workbench |

Ahora, deberá crear e importar la base de datos que está en el dump en la carpeta `assets` del back. Para ello, en la barra lateral, haga click en `Data Import/Restore`.

**Seleccione la opción para importar desde un archivo, ubique el dump en la carpeta `assets` del back y haga click en `new` junto a la base de datos. Llámela `bookstore`.**

|![book1c-import1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-import.png)|
|:---:|
|Figura 15: creación e import de la base de datos |

Haga click en `start import` y espere a que la importación finalice

|![book1c-import2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-import2.png)|
|:---:|
|Figura 16: importación finalizada |

Cierre esa pestaña y haga click en el botón de refrescar en la sección `Schemas` en la barra lateral. Verá que la base de datos ha sido creada e importada satisfactoriamente.

|![book1c-db](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-db.png)|
|:---:|
|Figura 17: base de datos del BookStore |

Ahora sí, si corra el back con el comando `npm start` verá que el BookStore muestra los libros, autores y editoriales que contiene la base de datos que acaba de crear.

## La conexión a la base de datos desde el back

### config.json

Para conectar el back a la base de datos se comenzó por crear el archivo `config/config.json` 

|![book1c-configjson](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-configjson.png)|
|:---:|
|Figura 18: archivo config.json |

En él se registran los datos necesarios para comunicarse y acceder a la base de datos. Si al crear la base de datos usted la configuró con un nombre distinto, o con nombre de usuario/contraseña diferentes, debe actualizar este archivo para que el back pueda acceder a ella.

Nota: este archivo en general nunca se publica en GitHub, pero puesto que este es un ejemplo educativo se incluyó en el repositorio.

Al mismo nivel que el `app.js`, se encuentran dos nuevos archivos (`config.js` y `db.js`)

### config.js

Este archivo hace uso de uno de los nuevos paquetes de esta iteración [nconf](https://www.npmjs.com/package/nconf). Este paquete se utiliza para reunir todos los aspectos de la configuración del back. En este caso, todos están en el archivo `config.json`.

|![book1c-configjs](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-configjs.png)|
|:---:|
|Figura 19: archivo config.js |

### db.js

El archivo `db.js` hace uso del nuevo paquete `mysql` que facilita la comunicación con la base de datos, y crea y configura la conexión a partir de los parámetros definidos en el archivo `config.js`.

|![book1c-dbjs](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-dbjs.png)|
|:---:|
|Figura 20: archivo db.js |

### app.js

Una vez creados estos archivos, se deben realizar modificaciones en el `app.js` para iniciar la conexión a la base de datos.

Para ello, se deben importar los archivos `config.js` y `db.js`.

Puede notar que la definición del puerto donde corre el back ya no está escrito en el `app.js`, sino que es el que se define en el `config.json` y se recupera a través del servidor de `conf`.

|![book1c-appjs](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-appjs.png)|
|:---:|
|Figura 21: archivo app.js |

La conexión a base de datos se inicia en el método `connectToDatabase`, que utiliza la conexión del `db.js`.

### Los servicios

Puede observar que los servicios ya no devuelven los archivos json de la carpeta assets, sino que utilizan la conexión del `db.js`.

|![book1c-booksrv](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-booksrv.png)|
|:---:|
|Figura 22: books.srv.js |

En la variable `query` se define la consulta que se va a realizar en la base de datos, y ésta se ejecuta por medio del método `db.connection.query` que recibe 3 parámetros (la petición, la lista de parámetros de la petición, la promesa que devolverá bien sea los datos o un error). 

Si se produce un error, se registra en el log y se devuelve al controlador un error. Para esto, se define un mensaje de error que el controlador enviará al front y que será mostrado al usuario (este proceso se explicará más adelante).

Si todo sale bien, se entrega al controlador los datos devueltos por la base de datos.

## El log

En esta iteración, se agrega un log al back para registrar los eventuales problemas que se podrían presentar.
Para ello se hace uso de [winston](https://www.npmjs.com/package/winston).

La configuración del log se define en el archivo `logger.js`.

|![book1c-loggerjs](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-loggerjs.png)|
|:---:|
|Figura 23: logger.js |

Se crea un logger que es por defecto de info, pero se definen dos transportes. Uno para un log combinado (donde se registrarán tanto los errores, como los logs de información) y otro exclusivo para errores. Estos archivos estarán ubicados en el directorio `logs`.

Este logger se importa después desde cada uno de los servicios y se utilizan dos métodos para realizar los registros:

* logger.info('El log') -> se escribirá en el log combinado
* logger.error('El error') -> se escribirá en el log de errores

|![book1c-combinedlog](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-combinedlog.png)|
|:---:|
|Figura 24: log combinado |

|![book1c-errorlog](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-errorlog.png)|
|:---:|
|Figura 9: log de errores |

## Los mensajes de error en el front

Para capturar los mensajes de error enviados desde el API REST y mostrarlos al usuario, se hace uso de `ngx-toastr`. Esta dependencia ha sido agregada y se importa tanto en el `app.module.ts` como en los componentes.

|![book1c-handle](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-errorlog.png)|
|:---:|
|Figura 25: método de manejo de errores |

Para capturar el error, en los servicios se ha agregado el método `handleError`, que es llamado por medio de un `catch` en las peticiones. El mensaje de error que se definió

|![book1c-catch](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-errorlog.png)|
|:---:|
|Figura 26: captura de la excepción |

De esta forma, si el servicio recibe un error del API REST, puede capturarlo en el `catch` y transmitírselo al componente para informar al usuario. 

|![book1c-catch](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-catch.png)|
|:---:|
|Figura 27: envío del error del servicio al componente |

En el componente, la suscripción ha sido actualizada para manejar los errores. En caso de recibir uno, el componente utiliza `toastrService` para mostrárselo al usuario.

|![book1c-toastr](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-errcomponent.png)|
|:---:|
|Figura 28: captura del error en la componente |

Puede probarlo modificando el back de modo que genere un error intencionalmente (por ejemplo cambiando el nombre de una tabla). En este caso, se hizo una modificación para que se produjera un error al intentar obtener la lista de autores. El mensaje que se le muestra al usuario se presenta a continuación:

|![book1c-authorListError](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-errorinterface.png)|
|:---:|
|Figura 29: ejemplo de mensaje de error |


