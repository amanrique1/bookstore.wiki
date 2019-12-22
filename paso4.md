# Paso 4

Los requerimientos de este nuevo paso son los siguientes:

1. Crear/editar/eliminar un autor
2. Crear/editar/eliminar una editorial
3. Crear/editar/eliminar un libro
4. Crear una crítica de un libro

Para cumplir con estos requerimientos se abordarán varios temas que se listan a continuación:

* ¿Cómo utilizar los formularios de Angular6 (binding, validación y reinicio)?
* ¿Cómo crear componentes compartidos más complejos (que no solo reciben datos, pero pueden informar e iniciar acciones en los componentes padres)?
* ¿Cómo agregar a la barra de navegación un item dropdown?
* ¿Cómo hacer pruebas unitarias a los servicios y al API?

## Checkout del paso 4

Deberá realizar el checkout tanto del proyecto del front como del back. 

Ejecute **en cada proyecto** los comandos:

`git fetch`

`git checkout paso-4`

`npm install`

Luego, inicie el back con

`npm start`

Y el front: 

`ng serve`

## 1. Crear, editar y eliminar un autor

|![book4-lista-autores](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-1-listaautores.png)|
|:---:|
|Figura 1: la lista de autores |

### Front

Del lado del front, para comenzar es necesario crear los componentes necesarios para este requerimiento.

Estos componentes son:

* AuthorCreateComponent
* AuthorEditComponent

La eliminación de un autor se hace directamente desde la lista de autores (es decir el componente AuthorListComponent.

#### AuthorCreateComponent

|![book4-2-crearautor](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-2-crearautor.png)|
|:---:|
|Figura 2: crear un autor |

**Formularios**

Para crear un autor es necesario hacer uso de los formularios de Angular.

Para que un formulario pueda representar a un objeto, es necesario tener en cuenta:

1. El formulario debe tener un identificador (**name**) y se le debe asignar un nombre y un tipo al objeto que lo representa. También se debe definir la acción a realizar cuando se envía el formulario **(ngSubmit)**.

`<form name="author" (ngSubmit)="f.form.valid && createAuthor()" #f="ngForm" novalidate>`

El `ngSubmit` define en este caso que **únicamente** si el formulario es válido (la validación se abordará más adelante en esta guía), se debe llamar la función `createAuthor()`.

2. Cada elemento del formulario debe hacer parte de un `form-group`, tanto el label como el input, textarea o date picker. A estos campos es a los que se les hace el `binding` con uno de los atributos del objeto a crear, en este caso un autor.

Por ejemplo, para el nombre del autor:

`<input type="text" name="authorName" class="form-control" id="authorName" [(ngModel)]="author.name" #authorName="ngModel" [ngClass]="{ 'is-invalid': f.submitted && authorName.invalid }" required>`

* **Name**: define el nombre/identificador del campo
* **[(ngModel)]**: asigna el atributo que representa el campo
* **required**: si está presente, quiere decir que es un campo que no es opcional y debe ser completado por el usuario

Los otros elementos están relacionados con la validación y serán explicados más adelante.

3. Debe tener por lo menos un botón `submit`, pero se pueden agregar otros botones que realizan diferentes acciones especificando que son de tipo `button` y no `submit`.

`<button type="submit" class="btn btn-primary">Create</button>`

`<button type="button" class="btn btn-danger" (click)="cancelCreation()">Cancel</button>`

Al boton de `type="submit"` no es necesario definirle una acción ya que ejecutará lo definido en el `ngSubmit`.
En el caso de los botones adicionales, como es el caso del botón cancelar, se le debe especificar que es tipo `button` (si no se especifica, el formulario asumirá que también es un botón submit y en este caso crearía un autor), y definir una acción en `(click)` (el nombre de la función a llamar).

4. Para utilizar los _datepickers_ de Angular es necesario especificar que el input es de ese tipo:

`ngbDatepicker #d="ngbDatepicker" (click)="d.toggle()"` 

|![book4-3-authorcreatecomponenthtml](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-3-formulariocrearautor.png)|
|:---:|
|Figura 3: AuthorCreateComponent - html |

**El binding en el Typescript del componente**

|![book4-4-authorcreatecomponenttype](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-4-authorcreatets.png)|
|:---:|
|Figura 4: AuthorCreateComponent - TypeScript |

Del lado del código del componente, basta con inicializar el objeto que se quiere crear y que va a ser representado en el formulario, y la función del `ngSubmit` (en este caso createAuthor()).

Puesto que se utiliza un **datepicker** para representar la fecha de nacimiento del autor, se debe tener en cuenta que el objeto retornado por este campo se debe convertir a un formato apropiado para enviar al API Rest.

Por esta razón se crea `author_create`, que no es más que una copia del objeto `author` del formulario, pero que especifica que la fecha está compuesta por la descomposición de `author.birthdate` (el atributo que obtiene el valor del **datepicker**):

`birthdate: this.author.birthdate.year + '-' + this.author.birthdate.month + '-' + this.author.birthdate.day,`

Es necesario crear este objeto intermedio porque modificar directamente `author.birthdate` crea inconsistencias, y luego no permite que el valor de la fecha se muestre efectivamente.

**El servicio**

|![book4-5-authorcreatesrv](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-5-authorcreatesrv.png)|
|:---:|
|Figura 5: servicio para crear un autor |

El servicio en este caso realiza una petición de tipo `post`. Ésta recibe como primer parámetro la URL del API Rest destinada a esta petición, y en segundo lugar el objeto a crear. En tercer lugar se envían los `headers` de la petición para no tener problemas de tipo `CORS`.

### API REST

#### Controlador

Del lado del controlador basta con definir la ruta, y especificar que es una petición de tipo **post**.

|![book4-6-authorsctrl](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-6-authorsctrl.png)|
|:---:|
|Figura 6: AuthorsCtrl |

El JSON enviado por el front que contiene el objeto que representa al autor se obtiene directamente de la petición:

`var author = req.body;`

Este objeto es el que se envía al servicio para poder proceder a la creación en la base de datos.

#### Servicio

Del lado de los servicios, se creó la función createAuthor que recibe por parámetro el autor a crear.

|![book4-7-authorssrvcreate](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-7-crearautor.png)|
|:---:|
|Figura 7: AuthorsSrv - createAuthor() |

Debido a las reglas de negocio, como por ejemplo que un autor no se puede registrar más de una vez, antes de crearlo se debe validar.

|![book4-8-authorssrvvalidate](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-8-validarautor.png)|
|:---:|
|Figura 8: AuthorsSrv - validateAuthor() |

En este caso se valida que no se encuentre otro autor con el mismo nombre y fecha de nacimiento en la base de datos. En el caso de que sí lo haya, se envía un error con el código 405:

`
error({
       errorCode: 405,
       errorMessage: 'There\'s already an author in the system with that name and birthdate. Check and try again.'
});
`

Este mensaje de error es enseguida mostrado al usuario para informarle por qué el autor no fue creado:

|![book4-9-authorsvalidateerror](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-9-rechazovalidarautor.png)|
|:---:|
|Figura 9: AuthorsSrv - validateAuthor() |

## Validación de los formularios

Un elemento importante de los formularios es su validación. Este constituye un primer control y contribuye a asegurar que los datos que ingresan a la base de datos son los que se esperaría que ingresaran.

|![book4-10-validateform](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-10-validacion.png)|
|:---:|
|Figura 10: validación de un formulario |

La validación implementada en este ejemplo es básica, pero se encarga de revisar que todos los campos necesarios hayan sido completados antes de enviar la petición desde el front al API REST.

Para lograrlo se tuvieron en cuenta los siguientes elementos:

1. En el (ngSubmit) del tag del formulario se debe especificar que la función solo debe ejecutarse si el formulario es válido (**f.form.valid**):

`(ngSubmit)="f.form.valid && createAuthor()"`

2. En cada uno de los campos se deben especificar tres cosas:

`<input type="text" name="authorImage" class="form-control" id="authorImage" [(ngModel)]="author.image" #authorImage="ngModel" [ngClass]="{ 'is-invalid': f.submitted && authorImage.invalid }" required>`

`<div class="invalid-feedback">`

   `<div>The author's description is missing</div>`

`</div>`

* **"ngModel"**: debe definirse un nombre para el campo y especificar que es de tipo ngModel
* **[ngClass]**: la clase css que se encarga de hacer que el borde del campo sea rojo es `is-invalid`. En la especificación del ngClass se activa esta clase si el formulario ha intentado ser enviado (_f.submitted_) y el campo ngModel es inválido (ej. _authorImage.invalid_)
* **El mensaje de error**: el mensaje de error en caso de que la validación arroje un error se define inmediatamente después del campo y su clase css es `invalid-feedback`.

En el caso del campo del _datepicker_ el tratamiento es un poco diferente:

|![book4-11-validatebirthdate](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-11-validacionbirthdate.png)|
|:---:|
|Figura 11: validación del campo de la fecha de nacimiento (datepicker) |

Aquí es necesario incluir tanto el `input` como el mensaje de error dentro de un div que tenga la clase `is-invalid`. 

El campo a su vez, es `is-invalid` si:

`[ngClass]="{'is-invalid': f.submitted && (authorBirthDate.untouched || authorBirthDate.invalid) }"`

Es decir si el formulario ha intentado ser enviado y el campo se encuentra vacío. Debido al _datepicker_ se debe validar si el campo es `untouched` (no se ha escrito o hecho click).

## Comunicación entre componentes @Output()

Hasta este punto, ya hemos utilizado los @Input() para transmitir información de un componente "padre" a un componente hijo. Lo mismo puede lograrse en el sentido contrario al utilizar @Output().

El ejemplo más sencillo es el botón de cancelar en el formato de creación de un autor. Cuando un usuario hace click en este botón, es necesario informarle al componente padre (AuthorListComponent) que el usuario ya no quiere crear un autor, y por tanto debe esconder este componente.

El botón "Cancel" es de tipo `button`, es decir que al ser presionado no ejecuta la función especificada en `(click)` y no la del `ngSubmit`.

|![book4-12-cancelhtml](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-12-htmlcancel.png)|
|:---:|
|Figura 12: código HTML del botón cancelar |

Esta función `cancel()` utiliza el @Output() de tipo EventEmitter que se convierte en el canal de comunicación del componente hijo al componente padre. De esta forma cuando el usuario presiona el botón cancelar, la función se encarga de emitir el evento a través del @Output()

|![book4-13-outputchild](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-13-outputchild.png)|
|:---:|
|Figura 13: el @Output() |

|![book4-14-cancelCreation](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-14-cancelCreation.png)|
|:---:|
|Figura 14: la función cancel() |

Este @Output() está ligado con una función del componente padre por medio de una anotación en el HTML del componente AuthorListComponent.

|![book4-15-outputparent](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-15-outputparent.png)|
|:---:|
|Figura 15: la anotación en el componente padre que hace referencia al @Output() |

La anotación `(cancel)="showHideCreate()"` quiere decir que el @Output() cuando se emite el @Output() `cancel` del componente hijo, se debe ejecutar la función `showHideCreate()` que es la que se encarga de esconder el componente.

|![book4-16-showHideCreate](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-16.showHideCreate.png)|
|:---:|
|Figura 16: función showHideCreate() en el AuthorListComponent |

Esta misma lógica se utiliza en repetidas ocasiones en este caso. Por ejemplo, el AuthorCreateComponent tiene dos @Output(): uno para cancelar, y otro para informarle al componente padre que un autor ha sido creado y que debe refrescar la lista de autores para incorporarlo.

## Edición de un autor

### Front

|![book4-17-authoredit](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-17-editauthor.png)|
|:---:|
|Figura 17: la edición de un autor |

Para editar un autor el proceso es el mismo que para crearlo. Se maneja el formulario y se utiliza un `binding` para que represente la información del autor tal como en la creación.

Lo que cambia es que ahora el formulario ya está lleno porque tiene la información inicial del autor. Esto se logra ya que cuando el componente se inicializa, lo primero que hace es recuperar la información del autor y se la asigna a la variable que representa al autor y que está en el `binding` del formulario.

|![book4-18-getauthor](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-18-getauthor.png)|
|:---:|
|Figura 18: la función que recupera la información del autor y se la asigna a la variable que lo representa |

**Nota**: se debe realizar convertir de formato la fecha de nacimiento puesto que el `datepicker` solo entiende objetos con tres atributos (día, mes y fecha), mientras que el atributo `birthdate` del autor es traído de la base de datos en el formato recuperado por ésta (Una cadena de texto YYYY-mm-dd).

Una vez el usuario ha hecho las modificaciones pertinentes, se llama al nuevo servicio que se encarga de modificar al autor. Recordemos que este servicio es de tipo PUT que quiere decir que se va a hacer una modificación sobre datos que ya están en la base de datos, a diferencia de POST que quiere decir que se van a crear por primera vez esos datos. Los datos del autor son enviados, al igual que en el POST de creación, en el segundo parámetro de la petición para 

|![book4-19-updateauthor](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-19-updateauthor.png)|
|:---:|
|Figura 19: el servicio updateAuthor(author) | 

### Back

Del lado del back, primero se definió en el API REST la ruta correspondiente. La información del autor se recupera del body del request.

|![book4-20-updateAuthorCtrl](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-20-updateAuthorCtrl.png)|
|:---:|
|Figura 20: la ruta en el API REST para la actualización de un autor | 

Cuando se ha recuperado la información del autor, ésta se pasa al servicio quien se encarga de validar las reglas de negocio (la misma de la creación del autor y que evita poder crear dos veces a un mismo autor). Si todo sale bien, se actualizan la información.

|![book4-21-updateAuthorSrv](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-21-updateAuthorSrv.png)|
|:---:|
|Figura 21: el servicio que se encarga de actualizar la información del autor | 

### El nuevo componente compartido

|![book4-22-listswapcomponent](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-22-booksInAuthorEdit.png)|
|:---:|
|Figura 22: el nuevo componente compartido ListSwapComponent | 

Un nuevo componente compartido ha sido creado en este paso. Este componente corresponde a dos listas entre las cuales se pueden intercambiar elementos y se utiliza tanto para la edición de un autor, como para la creación de un libro (esto se explicará más adelante).

Este componente compartido, ListSwapComponent, se comunica con el componente padre que la utiliza a través de los @Output() que se explicaron en la sección anterior, pero no solo informa algo sino que también transmite propiamente información. En este caso, cada vez que los elementos de la columna izquierda cambian, la nueva lista es enviada al componente padre.

Para lograr esto, hay un ligero cambio en la especificación de la función que está atada en el componente padre y el EventEmitter. La función debe recibir como parámetro un objeto $event. Este objeto en este caso es la lista actualizada de libros del autor, la cual es asignada al autor que se está editando.

|![books4-23-listswaptag](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-23-listswaptag.png)|
|:---:|
|Figura 23: el nuevo componente compartido ListSwapComponent | 

|![books4-24-updateBook](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-24-updateBook.png)|
|:---:|
|Figura 24: la función que actualiza los libros del autor de acuerdo con la información recibida del ListSwapComponent | 

#### ¿Cómo funciona?

Para que el componente sea genérico se especificó que reciba cuatro elementos:

1. El título de la columna de la izquierda `leftTitle`
2. El título de la columna de la derecha `rightTitle`
3. La lista inicial de elementos de la izquierda `left`
4. La lista inicial de elementos de la derecha `right`

|![book4-25-basicelementslsc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-25-basicelementslsc.png)|
|:---:|
|Figura 25: elementos básicos del ListSwapComponent | 

Siempre que se presiona en un elemento, se actualiza el elemento seleccionado `selectedItem`. Esto para modificar la clase css del elemento y habilitar el botón correspondiente para mover el elemento a la otra lista.

|![book4-26-selecteditem](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-26-selecteditem.png)|
|:---:|
|Figura 26: el usuario selecciona un elemento de una de las listas |

Este efecto se logra especificando dentro del tag de los elementos y de los botones un [ngClass].

En el caso de los elementos de la lista, el tag incluye:

`[ngClass]="{ 'active': selectedItem.id == item.id }"` 

Lo que esto quiere decir es que la clase css del elemento es `active` si el id del `item` es igual al id del `selectedItem`. Puesto que cuando un usuario selecciona un item el valor del `selectedItem` cambia, esto asegura que la clase css del elemento activo cambie también:

(click)="select(item)"

|![book4-27-selectitem](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-27-selectitem.png)|
|:---:|
|Figura 27: select(item) |

En el caso de los botones, el tag es diferente. El código HTML especifica que hay dos botones: uno para mover un element de la lista de la derecha a la lista de la izquierda, y el otro para mover un elemento de la lista de la derecha a la lista de la izquierda.

Para lograr mostrar únicamente el botón que mueve de izquierda a derecha si el elemento seleccionado está en la columna de la izquierda, o el botón de derecha a izquierda si el elemento seleccionado está en la columna de la derecha, se utilizan un `*ngIf`:

`<button type="button" class="btn btn-outline-primary" *ngIf="left.includes(selectedItem)" `(click)="addToRight()"><span class="fa fa-chevron-right"></span></button>`

`<button type="button" class="btn btn-outline-primary" *ngIf="right.includes(selectedItem)"(click)="addToLeft()"><span class="fa fa-chevron-left"></span></button>`

De esta forma se valida que solo se active el botón que cumpla con la condición de que la lista que le corresponde incluye el elemento seleccionado. Es decir que si la lista de la izquierda `left` incluye el elemento seleccionado `selectedItem` (`*ngIf="left.includes(selectedItem)" `), el usuario tiene la posibilidad de mover ese elemento a la lista de la derecha y por lo tanto la condición se cumple, el botón se vuelve visible y si el usuario lo presiona se ejecuta la función `addToLeft()` (`(click)="addToRight()"`).

|![books4-28-lschtml](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/books4-28-lschtml.png)|
|:---:|
|Figura 28: el código HTML del ListSwapComponent |

Las funciones `addToLeft()` y `addToRight()` se encargan de mover el elemento a la nueva lista, y en el caso de `addToLeft()` de emitir el cambio para que el componente padre pueda actualizar la lista que le interesa `this.updateLeft.emit(this.left);`.

|![books4-29-addToLeft](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-29-addToLeft.png)|
|:---:|
|Figura 29: la función addToLeft() del ListSwapComponent |

**Nota**: el componente fue pensado para que **la columna de la izquierda** sea siempre la de interés. Esto se verá en el otro uso que se le da en la edición de un libro.

## Eliminar un autor

Para eliminar un autor se agrego el botón rojo al lado del nombre de cada autor en el AuthorListComponent.

Cuando un usuario presiona este botón se ejecuta la función `deleteAuthor()`. En esta función se introduce un nuevo elemento a la aplicación que son los `modalDialogService` para crear ventanas de confirmación.

|![book4-30-deleteAuthor](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-30-deleteAuthor.png)|
|:---:|
|Figura 30: el diálogo de confirmación para eliminar un autor y todos sus libros del BookStore |

Para agregarlos fue necesario instalar una nueva dependencia: [ngx-modal-dialog](https://www.npmjs.com/package/ngx-modal-dialog).

Con `ngx-modal-dialog` se puede crear cualquier tipo de ventana de diálogo. Para abrir una ventana se utiliza el código que se encuentra en la función deleteAuthor():

|![book4-31-confirmdelete](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-31-confirmdelete.png)|
|:---:|
|Figura 31: la función deleteAuthor() |

Entre los parámetros necesarios para mostrar la ventana se encuentra `childComponent`. En este caso, puesto que la ventana era de confirmación y no requería nada especial, se utilizó el componente que viene por defecto en `ngx-modal-dialog` (`SimpleModalComponent`), pero usted puede crear su propio componente y ubicarlo allí para que sea eso lo que se muestre.

Esto quiere decir que allí se puede mostrar tanto una galería de imágenes, como una encuesta, etc. en función del componente que se asigne a la ventana.

En el caso del `SimpleModalComponent`, se puede especificar qué botones tiene el diálogo, su clase css (si no se especifica, la clase por defecto es `btn-primary`) y la acción que se debe realizar cuando cada uno es presionado. 

En este caso hay dos opciones. El botón "No" que cierra la ventana, y el botón "Yes" de tipo `btn-danger` que procede a eliminar al autor y a sus libros.

Para esto se utiliza el nuevo servicio. Este a diferencia de los otros métodos de HTTP que ya se han utilizado (GET, POST y PUT) hace uso de DELETE.

|![book4-32-deleteAuthorSrv](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-32-deleteAuthorSrv.png)|
|:---:|
|Figura 32: el servicio para borrar un autor |

Del lado del Back, se definió en el controlador la ruta para borrar un autor:

|![book4-33-deleteAuthorCtrl](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-33-deleteAuthorCtrl.png)|
|:---:|
|Figura 33: la ruta para borrar un autor en el API REST |

Y en los servicios la lógica para borrarlo:

|![book4-34-deleteAuthorSrvBack](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-34-deleteAuthorSrvBack.png)|
|:---:|
|Figura 34: el servicio que se encarga de borrar a un autor de la base de datos |

Primero se borran los libros (no es necesario borrar de la tabla AUTHOR_BOOK puesto que por la referencia que tiene book_id a id, las filas se borrarán automáticamente de esa tabla) y finalmente el autor.

## 2. Crear, editar y eliminar una editorial

El desarrollo de este requerimiento es igual al de un autor.

La única diferencia es la validación de las reglas de negocio pues en este caso se espera que dos editoriales nunca tengan el mismo nombre:

|![book4-35-validateEditorial](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-35-validateEditorial.png)|
|:---:|
|Figura 35: la función que valida la creación/edición de una editorial |

## 3. Crear, editar y eliminar un libro

La implementación de este requerimiento también es igual al caso de los autores y las editoriales.

En este caso, las reglas de negocio que se validan es que dos libros no puedan tener el mismo ISBN:

|![book4-36-validateBook](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-36-validateBook.png)|
|:---:|
|Figura 36: la función que valida la creación/edición de un libro |

También, tanto para la creación como para la edición de un libro se utiliza el componente compartido `ListSwapComponent` para asignarle los autores:

|![book4-37-lscbook](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-37-lscbook.png)|
|:---:|
|Figura 37: el componente ListSwapComponent reutilizado para la creación/edición de un libro |

En este caso, los elementos de las listas son los autores en el BookStore. En la lista de la izquierda están los autores de un libro, mientras que en la lista de la derecha todos los otros autores del BookStore.

En el caso de la creación, la lista de la izquierda se inicializa vacía, mientras que la lista de la derecha inicia con todos los autores que han sido creados.

### Dropdown menu en el navbar

Para crear un libro, se decidió agregar al nav bar de la aplicación un menú.

|![book4-37a-lscbook](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-37a-dropdownMenu.png)|
|:---:|
|Figura 37a: el dropdown menu del navbar |

Esto es posible utilizando las clases de Bootstrap 4 relacionadas con el dropdown.

Primero es necesario especificar que la pestaña del navbar será de tipo `dropdown`:

`li class="nav-item dropdown"`

Luego, se define el botón que mostrará o esconderá las opciones:

`<a class="nav-link dropdown-toggle" href="#" id="navbarDropdown" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false"> Books` </a>`

Y finalmente se definen las opciones del menú con sus respectivos links:

`<div class="dropdown-menu" aria-labelledby="navbarDropdown">`

` <a class="dropdown-item"class="nav-item nav-link" routerLink="/books/list">See all</a>`

` <div class="dropdown-divider"></div>`

` <a class="dropdown-item"class="nav-item nav-link" routerLink="/books/add">Add new book</a>`

`</div>`

|![book4-37b-dropDownMenu](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-37b-dropdownMenu.png)|
|:---:|
|Figura 37b: código HTML del dropdown menu del NavBar |

## 4. Crear una crítica de un libro

Para crear una crítica de un libro se creó el componente BookAddReviewComponent el cual se insertó en el componente padre BookDetailsComponent:

|![book4-38-lscbook](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-38-addReview.png)|
|:---:|
|Figura 38: el nuevo componente BookAddReviewComponent |

Cuando un usuario agrega una crítica, el componente que muestra la lista de críticas debe actualizarse para reflejar los cambios. 

Puesto que en este caso ya no se habla únicamente de comunicación entre dos componentes sino entre tres (el componente padre BookDetailComponent y los componentes BookAddReviewComponent y BookReviewListComponent), se acude a utilizar otro tipo adicional de comunicación entre componentes.

### Comunicación entre un componente padre y un componente hijo a través de @ViewChild()

Hasta ahora la comunicación entre componentes padres y componentes hijos se ha basado en los @Output() de tipo EventEmitter. 

A través de estos elementos se pueden emitir señales entre componentes, e incluso información como se vio en el caso del componente compartido de las dos listas. Sin embargo, este elemento no ejerce un control directo de un componente a otro.

Para eso se pueden definir los elementos @ViewChild(). Basta con que el componente padre cree una variable así sobre uno de sus componentes hijos. En este ejemplo, en el componente BookDetailComponent se creó una variable de este tipo sobre el BookReviewListComponent.

|![book4-39-viewChild](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-39-viewChild.png)|
|:---:|
|Figura 39: el componente BookReviewListComponent como una variable del BookDetailComponent |

Cuando un usuario crea una crítica, el @Output() del BookAddReviewComponent emite una señal que le informa al BookDetailComponent que el libro tiene una nueva crítica. La función que se ejecuta en ese caso es updateReviews().

|![book4-40-updateReviews](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-40-updateReviews.png)|
|:---:|
|Figura 40: la funcion updateReviews() del BookDetailComponent |

Esta función utiliza la variable @ViewChild() que se definió para el BookReviewListComponent y ejecuta la función de ese componente que se encarga de actualizar las críticas `this.reviewListComponent.getReviews();`

|![book4-41-postReview](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-41-postReview.png)|
|:---:|
|Figura 41: un usuario quiere agregar una crítica |

|![book4-42-reviewAdded](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-42-reviewAdded.png)|
|:---:|
|Figura 42: la crítica ha sido agregada |

### Reiniciar un formulario

Cuando la crítica ha sido enviada, los campos del formulario deben reiniciarse y quedar listos para escribir otra crítica. 

Si el formulario no se reinicia correctamente, y se borra el contenido de los campos, la validación va a asumir que es un error y que los campos no son válidos pues están vacíos.

Para reiniciarlo, es necesario hacer dos cosas:

1. En el tag del form, en la especificación del (ngSubmit), se pasa por parámetro a la función postReview() el formulario

`<form name="post" (ngSubmit)="reviewForm.form.valid && postReview(reviewForm)" #reviewForm="ngForm" novalidate>`

2. La función recibe el formulario de tipo ngForm, y cuando la crítica ha sido agregada reinicia el formulario:

`reviewForm.resetForm();`

|![book4-43-postReview](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-43-postReview.png)|
|:---:|
|Figura 43: reinicialización del formulario |

## Las pruebas unitarias de los servicios del `back`

Cada capa del proyecto debe tener un conjunto de pruebas definido. 

En el caso del proyecto del front se encuentran las pruebas unitarias de los componentes que se ejecutan al correr `ng test`.

Para el API REST (los controladores del back) están las pruebas de Postman.

Hacen falta las pruebas unitarias de los servicios del back.

Para ello se utilizan dos paquetes: [mocha](https://www.npmjs.com/package/mocha) y [chai](https://www.npmjs.com/package/chai). Estas "librerías" de pruebas permiten escribir las pruebas en un lenguaje casi natural (ej. "it should return a list of books).

Los dos paquetes fueron instalados con los comandos:

`npm install chai`

`npm install mocha`

El archivo `package.json` fue modificado para que incluyera un script para ejecutar las pruebas, y otro script para ejecutar las pruebas y generar un archivo de cubrimiento de las mismas a través de otro paquete: [istanbul](https://www.npmjs.com/package/istanbul).

El script que ejecuta las pruebas es `"test": "NODE_ENV=test nyc mocha --exit"`

Este script especifica que el `NODE_ENV` es `test` para que las pruebas se ejecuten sobre la base de datos de pruebas (ya se explicará qué es) y nyc mocha ejecuta las pruebas. La anotación "--exit" se agrega para que el proceso termine, de lo contrario se seguirá ejecutando en consola.

|![book4-44-scriptNPMTEST](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-44-scriptnpmtest.png)|
|:---:|
|Figura 44: script `npm test` |

El segundo script que fue agregado es `coverage`.

`"coverage": "nyc --reporter=lcov --reporter=text-lcov npm test"`

En este se especifica que se quiere generar un archivo de cubrimiento de pruebas de tipo `lcov` que es el que reconoce SonarQube (para más información sobre la integración continua de las pruebas, haga click [aquí](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/jenkinsback).

### La base de datos para las pruebas

Al ejecutar las pruebas es conveniente que la base de datos sobre las que se ejecutan sea una específica para este proceso. 

Esta base de datos es una copia exacta de la base que se utiliza para el desarrollo de la aplicación, pero se encuentra vacía.

Puede crearla en `MySQLWorkbench` a partir del dump `bookstore_test` que se encuentra en la carpeta `assets` del proyecto. El proceso para crear la base de datos es el mismo que se explicó en el [paso-1c](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/bookpaso1c).

Cuando la base datos de pruebas ha sido creada, debe configurarse en el proyecto del back. Para ello se siguieron los siguientes pasos:

1. Agregarla al archivo `config/config.json`

|![book4-45-configjson](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-45-configjson.png)|
|:---:|
|Figura 45: el archivo `config.json` |

2. Modificar el archivo `db.js` para que en función del `NODE_ENV` elija cuál base de datos utilizar:

|![book4-46-dbjs](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-46-dbjs.png)|
|:---:|
|Figura 46: el archivo `db.js` |

Ya con esto, al correr el comando `npm test` podemos estar seguros que las pruebas se ejecutarán sobre la base de datos `bookstore_test`.

### La escritura de las pruebas

Los archivos de las pruebas se encuentran dentro de la carpeta `test`. Allí encontrará tres archivos, uno por cada servicio. Las pruebas se escriben en JavaScript.

Primero, verá que los tres archivos de pruebas inician con la importación de `assert` de `chai` (para poder hacer las validaciones de las pruebas), y de los servicios que se utilizarán en las pruebas.

A partir de ahí, las pruebas se encuentran en bloques.

Comienza por `describe`.

`describe('Book\'s service unit tests', function () {`

El primer parámetro es el texto que aparecerá en la consola cuando se están ejecutando las pruebas. En este caso este bloque tendrá el título "Book's service unit tests".

Puede crear tantos bloques `describe` dentro de otros bloques `describe` como quiera.

En el caso del `books.js` verá que dentro del bloque inicial se encuentran dos bloques: `Initial state` y `Creating books`.

Dentro de esos bloques, dentro de las funciones que comienzan por `it` es donde se escriben propiamente las pruebas.

En el caso de `Initial state` se quiere validar que la base de datos se encuentre vacía, por eso:

`it('should return the list of books', function (done) {`

|![book4-47-pruebasestadoinicial](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-47-initalstate.png)|
|:---:|
|Figura 47: las pruebas del estado inicial |

Como se puede ver, se utiliza el servicio `getAllBooks`, y se valida con `assert` que no haya libros en el BookStore:

`assert.equal(list.length, 0);`

La función equal arrojará un error en caso de que esto no sea así.

**Nota**: el primer parámetro de la función corresponde a lo que se va a evaluar, mientras que el segundo parámetro es el valor que se espera que arroje la prueba. Por eso el 0.

#### done()

La promesa `done()` sirve para que mocha sepa cuando una prueba ha terminado. Por eso es un parámetro de la función de la prueba, y se llama una vez se han hecho las validaciones correspondientes.

Esta promesa puede recibir un parámetro que se utiliza cuando hay errores en las pruebas `done(err);`

#### before() y after()

Existen varias funciones que pueden ejecutarse en un momento específico.

* before -> al comienzo de la ejecución de las pruebas `it` dentro de un bloque `describe`
* after -> al finalizar la ejecución de las pruebas `it` dentro de un bloque `describe`
* beforeEach -> antes de ejecutar **cada una** de las pruebas `it` dentro de un bloque `describe`
* afterEach -> al finalizar la ejecución de **cada una** las pruebas `it` dentro de un bloque `describe`

En este caso se definió una función `before` y otra `after`. La función before inicializa las variables que se van a utilizar en las pruebas, y la función after borra todo el contenido de la base de datos.

|![book4-48-before](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-48-before.png)|
|:---:|
|Figura 48: ejemplo de una función before() (Books.js) |

|![book4-49-after](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-49-after.png)|
|:---:|
|Figura 49: ejemplo de una función after() (Books.js) |

#### assert

Verá que en las pruebas escritas hay varias validaciones utilizadas:

* assert.equal(actual, expected) que se explicó un poco más arriba
* assert.notEqual(actual, expected) que valida que los dos objetos no sean iguales
* assert.isNotOk(boolean, string) cuando se quiere mostrar que algo no está bien
* assert.isOk(boolean, string) cuando se quiere mostrar que algo sí está bien

Se recomienda revisar con más detalle la documentación de [chai](https://www.chaijs.com/guide/styles/#assert) para conocer todas las validaciones que ofrece la herramienta.

### Ejecución de las pruebas

Para ejecutar las pruebas en local basta con ejecutar el comando `npm test`.

Verá el resultado de las pruebas y del cubrimiento generado por Istanbul en la consola:

|![book4-50-testresults](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book4-50-testresults.png)|
|:---:|
|Figura 49: ejecución de `npm test` |