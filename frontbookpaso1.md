# Ejemplo Book NG Paso 1

Angular es un framework para desarrollar aplicaciones web de una sola página \(Single Page applications\) en _typescript_. Una aplicación web en Angular está conformada por un conjunto de componentes donde cada uno representa una interacción concreta del usuario con la aplicación. Por ejemplo, un componente que despliegue una galería de fotos, o una lista de elementos que se pueden seleccionar, una forma para ingresar información etc.

Los componentes de Angular pueden agruparse en _Módulos_. Una aplicación Angular tendrá módulos, componentes y servicios que son responsables por la funcionalidad específica de la aplicación como por ejemplo invocar el backend, traer información de una cookie, etc.

Vamos a ir desarrollando el ejemplo de Book paso por paso introduciendo conceptos nuevos cada vez.

## Clonar el paso y ejecutarlo

## Paso-1: listar los libros en una Galería, autores y las editoriales en listas simples.



| URL: |https://github.com/Uniandes-isis2603/frontstepbystep.git|
|----|----|
|**Release**:| git checkout -f paso-1a|

## Funcionalidad

En el `paso-1` implementamos el requerimiento de desplegar la lista de libros en una galería, la lista de autores en una lista simple y la lista de editoriales en una lista simple. La aplicación es _responsive_.

Al iniciar la aplicación se despliega  una barra de menús con las opciones `Books`, `Authors` y `Editorials`.

Cuando el usuario selecciona `Books` se despliegan los libros en formato galería donde cada libro es presentado por la imagen de su portada.

|![Paso1 Galeria books](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookListPaso1.png)|
|:---:|
|Figura 1: lista de libros |

Cuando el usuario selecciona `Authors` se despliega la lista de autores.

|![AutoresPaso1.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/AuthorListPaso1.png)|
|:---:|
|Figura 2: lista de autores |

Cuando el usuario selecciona `Editorials` se despliega la lista de editoriales.

|![EditorialesPaso1.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/EditorialListPaso1.png)|
|:---:|
|Figura 3: lista de editoriales |

## Diseño global

A continuación mostramos una versión simplificada del diagrama del diseño global de la aplicación (incluye únicamente lo relacionado con `book` para efectos de claridad).

**Aclaración**: este diagrama no incluye los elementos relacionados con las pruebas de los componentes. Este tema se abordará más adelante.

|![Paso1-FronfBook-Diagrama.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/DiagramaPaso1.png)|
|:---:|
|Figura 4: diagrama del diseño de la aplicación |

Se puede observar que el módulo principal `AppModule` es el que reagrupa a los demás elementos. En él se reunen los demás módulos de la aplicación, el `AppComponent` y el router `AppRoutingModule`, que se explicará con más detalle posteriormente.

De este módulo principal se desprende el módulo `BookModule` (al igual que los módulos `AuthorModule` y `EditorialModule`). A su vez, cada uno de ellos tiene una asociación con el router que permite la navegación, un servicio para todos sus componentes, y en este primer paso, un único componente . 

Estos componentes `BookListComponent`, `AuthorListComponent` y `EditorialListComponent` son los que se encargan de mostrar las listas de libros, autores y editoriales. Para ello utilizan los servicios (`BookService`, `AuthorService` y `EditorialService`) que se encargan de suministrarles los datos. A partir de los datos, los componentes utilizan los modelos `Book`, `Author` y `Editorial` para entenderlos y tratarlos de la forma que corresponde.

En las siguientes secciones vamos a explicar los elementos de la aplicación que no se encontraban en el ejemplo del ShoppingCart: El servicio, el router y las pruebas.

## Servicios

Los servicios son los elementos de la aplicación que se encargan de comunicar a los componentes con el `back` de la aplicación. Es decir, que a través de ellos, los componentes reciben aquello que van a mostrar, o realizan las transacciones.

A continuación se muestra el código del servicio `BookService`:

|![BookServicePaso1aFinal.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookServicePaso1.png)|
|:---:|
|Figura 5: diagrama del diseño de la aplicación |

El servicio importa el marcador `Injectable` (que le sirve a Angular para identificar que es una clase disponible para creación e instanciación) y una instacia de `Observable`.

Este último facilita la transmisión de datos de los servicios a los componentes, por medio de una `suscripción` con el servicio (a través del método subscribe). Esa subscripción se convierte en el canal por el que llegan los datos al componente de manera asíncrona (https://angular.io/guide/observables). 

Para efectos de este `paso 1a`, los servicios no conectan con un verdadero back. Lo que en el `paso 1b` se convertirá en la dirección del `back`, en este caso es la dirección de los jsons en local (`API_URL` + `books` || `authors` || `editorials`) que contienen las listas de autores, libros y editoriales. Estos jsons están ubicados en la carpeta `assets`.

## Router

El `AppRoutingModule` es el módulo router de la aplicación, y funciona gracias a los paquetes `Routes` y `RouterModule` de la libería `@angular/router`. 

|![Router1a.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/RoutingModulePaso1.png)|
|:---:|
|Figura 6: AppRoutingModule |

Su utilización es sencilla.

La lista `routes` reagrupa todas las rutas de la aplicación. Para cada una de ellas, además de definir un path (la URL), es importante asignar el componente que se encargará de servirle. 

Para efectos de organización, el router de esta aplicación define tres paths principales (`books`, `authors` y `editorials`) que tienen `children`, es decir rutas que continúan a partir de esa raíz (ej. books/list).

Los demás módulos deben importar el `AppRoutingModule` para utilizar bien sea los métodos que permiten la navegación, o los `routerLink` en los archivos HTML para navegar de un path a otro.

|![AppComponentHtmlPaso1.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/RouterLinkPaso1.png)|
|:---:|
|Figura 7: utilización de routerLink en AppComponent.html |

## Pruebas

Angular cuenta con paquetes de pruebas que se encuentran en la librería `@angular/core/testing`. Las pruebas que se pueden realizar con esos paquetes varían desde pruebas unitarias, hasta pruebas más interesantes de interfaz.

La arquitectura de estas pruebas se muestra en un diagrama simplificado a continuación (no incluye las pruebas del componente `EditorialListComponent`):

|![Paso1-PruebasBook.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/EstructuraPruebasPaso1.png)|
|:---:|
|Figura 8: diagrama simplificado de pruebas |

Al crear un nuevo componente por medio del CLI de Angular, este le crea a cada componente su spec de pruebas correspondiente (ej. `book-list.component.spec.ts`).

En estos archivos `.spec.ts` se definen las pruebas para el componente que le corresponde. 

La estructura básica del archivo comienza con los imports de los elementos necesarios para las pruebas. Todas estas estarán escritas dentro de un "contenedor" `describe`. 

Antes de comenzar a describir las pruebas, es necesario definir ciertas acciones a realizar antes de cada prueba. Esto se realiza en los métodos `beforeEach`.

|![BookServiceDescribe.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/PruebasBookList1.png)|
|:---:|
|Figura 9: book-list.component.spec.ts - describe y before each  |

El primer `beforeEach` se encarga de hacer las declaraciones necesarias para que las pruebas compilen.

El segundo define que en este caso la variable `fixture` crea el componente. La instancia de ese componente creado se guarda en `component` y es sobre esa variable que luego se hacen las pruebas.

En este ejemplo se definieron 3 pruebas para cada componente. 

En el caso de la lista de libros:

|![PruebasBookListComponent.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/PruebasBookList2.png)|
|:---:|
|Figura 11: book-list.component.spec.ts - pruebas |

Cada prueba se escribe dentro de un `it`, el String que corresponde al primer parámetro es el título de la prueba. El segundo es la función que evalúa la prueba.

La primera prueba corresponde a la básica que verifica que el componente se puede crear de manera correcta. 

La segunda verifica que la lista de libros del componente sea tal como se espera. La lista es comparada con el json local (en la carpeta `assets`) que contiene la lista completa de libros en tamaño, y en la verificación de algunos de los objetos en la tercera prueba. 

En este primer `paso 1a`, la lista es el mismo archivo así que la prueba es obvia, pero esto cambiará a partir del `paso 1b` que conecta el front con el back.

### Ejecución de las pruebas

Las pruebas se ejecutan con el comando `ng test`.

Normalmente, Angular abre una ventana en el navegador `Chrome` si está instalado para mostrar los resultados.

Pensando en la integración continua, el proyecto se configuró para que utilice `PhantomJS` (un navegador `headless`) que muestra el resultado de las pruebas en consola. De esta manera, las pruebas se pueden ejecutar por ejemplo en Jenkins.

|![PruebasBookListComponent.png](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/PruebasPaso1PhantomJS.png)|
|:---:|
|Figura 12: ejemplo de la ejecución de las pruebas utilizando PhantomJs |
