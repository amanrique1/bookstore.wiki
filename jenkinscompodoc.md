# Documentación del Front en Angular 6 (Jenkins + Compodoc + Github Pages)

La generación y la documentación del código hacen parte del proceso de integración continua.

Este tutorial busca explicar cómo generar desde Jenkins la documentación de una aplicación en Angular 6 por medio de un paquete llamado [Compodoc](https://www.npmjs.com/package/compodoc), y publicarlo en Github Pages.

Al final de este tutorial, podrán ver la documentación de su código disponible en línea de esta forma:

https://danieldluyzo.github.io/test-doc/

### Compodoc

Compodoc es una herramienta para la generación de documentación de aplicaciones Angular.

Este video presenta sus principales usos: https://youtu.be/xJSKZ1DE4Go

### Instalación y configuración

Para instalar Compodoc en su proyecto ejecute el siguiente comando:

`npm install -g @compodoc/compodoc --save`

En el archivo `package.json`, agregue los siguientes scripts:

`"compodoc": "./node_modules/.bin/compodoc -p src/tsconfig.app.json -w -s"`

`"compodoc-jenkins": "./node_modules/.bin/compodoc -p src/tsconfig.app.json"`

![compodoc-scripts](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-1-scripts.png)
|:---:|
|Figura 1: scripts para correr Compodoc |

### ¿Cómo documentar el código?

Compodoc reconoce la documentación del código que está ÚNICAMENTE en este formato:

![compodoc-permitida](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-2-permitida.png)
|:---:|
|Figura 2: documentación permitida por Compodoc |

Para ver ejemplos de la documentación puede ver [este link](https://github.com/Uniandes-isis2603/frontstepbystep/tree/paso-3).

![doccompodoc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-3-documentacion.png)
|:---:|
|Figura 3: ejemplo de la documentación del código |

### ¿Cómo generar la documentación?

Para generar la documentación utilizando Compodoc, se utilizan los scripts que se agregaron al `package.json`:

`npm run compodoc` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código, y la correrá en local (es decir que si accede a `localhost:8080` (por defecto) podrá verla

![compodoclocal](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-4-local.png)
|:---:|
|Figura 4: documentación corriendo en local |

`npm run compodoc-jenkins` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código (Se utilizará en Jenkins ya que genera la documentación, mas no bloquea la consola)

## GitHub Pages

GitHub Pages es una herramienta de GitHub para crear fácilmente páginas web, por eso es ideal para montar la documentación de la aplicación en línea dentro del proceso de integración continua.

### ¿Cómo funciona?

Para poder crear una página de GitHub Pages para la documentación de su proyecto se cuenta con varias opciones. Las dos más relevantes son:

1. La primera es crear una rama "solitaria" dentro del mismo repositorio del código, la cual **obligatoriamente**
debe llamarse **gh-pages**. Es esta rama contendría únicamente los archivos generados por Compodoc (es decir los que se encuentran en la carpeta /documentation al mismo nivel del `package.json`).
2. La segunda, y la que se detallará a profundidad en este tutorial, es crear un repositorio aparte para la documentación. Allí, tiene la opción de ubicar los archivos bien sea en la rama `master` o crear una rama `gh-pages`. 

Para más detalles sobre la configuración de GitHub Pages, haga click [aquí](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/).

En este caso, se creó un repositorio aparte (opción 2) y dentro de él se creó una rama 'gh-pages'.

Para habilitar la creación del sitio Web, diríjase a la pestaña `Settings` de su repositorio

![ghpages1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-5-ghpconf.png)
|:---:|
|Figura 5: configuración de GitHub Pages - parte 1 |

Y descienda hasta encontrar la sección 'GitHub Pages'. 

![ghpages2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-6-ghpconf.png)
|:---:|
|Figura 6: configuración de GitHub Pages - parte 2 |

Haga click en Source y elija la rama donde va a publicar la documentación (master o gh-pages) 

**Atención**: ya debe haber creado manualmente la rama `gh-pages` pues no es creada automáticamente por GitHub.

![ghpages3](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-7-ghpconf.png)
|:---:|
|Figura 7: configuración de GitHub Pages - parte 3 |

Guarde los cambios. El repositorio ya está listo.

## Generación y publicación de la documentación desde Jenkins

**Nota**: Antes de proceder con la configuración, asegúrese de haber seguido los pasos [aquí](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/Integraci%C3%B3n-Continua---Instalaci%C3%B3n) para configurar Jenkins. En particular instalar el plugin de NodeJs y definir los paquetes globales a instalar (entre ellos `@compodoc/compodoc`)

En el [tutorial de pruebas y cubrimiento del Front](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/jenkinsfront) se explicó cómo probar la aplicación en Angular. Lo que se va a explicar a continuación lo puede agregar a esa tarea, o crear una aparte.

### La primera tarea

Dentro de la tarea que configuró para las pruebas o la que creó aparte, agregue este comando:

`npm run compodoc-jenkins`

![ghpages-gen-doc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-8-ghpgendoc.png)
|:---:|
|Figura 8: comando generación de la documentación |

Si ejecuta esta tarea debería ver lo siguiente:

![ghpages-builddoc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-9-builddoc.png)
|:---:|
|Figura 9: generación de la documentación en Jenkins |

### El Plugin

Una vez se ha ejecutado la tarea anterior, la documentación ha sido generada y está disponible en el workspace de esa tarea. 

Puesto que el repositorio donde vamos a albergar la documentación es diferente, debemos instalar el plugin `Copy Artifact Plugin`. Para ello, diríjase a la sección "Manage Jenkins" desde el tablero de control principal de Jenkins, y seleccione la opción "Manage Plugins".

![ghpages-plugins](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-10-plugins.png)
|:---:|
|Figura 10: 'Manage plugins' |

Allí, seleccione la pestaña "Available", escriba en la barra de búsqueda "Copy Artifact Plugin", selecciónelo y haga click en "Install without restart". Espere que la instalación termine y vuelva al tablero principal.

### La segunda tarea

El objetivo de esta tarea es copiar:

- Copiar los archivos generados por Compodoc
- Subirlos al repositorio dedicado a la documentación que funcionará en GitHub Pages

Cee una nueva tarea de tipo "Freestyle project". Asígnele el nombre que prefiera.

Configure el repositorio. Esta vez es importante especificar un nombre para este repositorio, así como la rama sobre la que se va a publicar la documentación:

* Debe hacer click en "Advanced" y definir un nombre para el repositorio. En este caso se definió 'gh-pages'
* Debe definir el "Branch Specifier". En este caso, puesto que la documentación va a estar alojada en la rama 'gh-pages' se especifica ese nombre.

![ghpages-git](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-11-git.png)
|:---:|
|Figura 11: configuración del repositorio de la tarea 2 |

Luego, en la configuración del Build, agregue un paso de tipo "Copy artifacts from another project" 

![ghpages-copy](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-12-copy.png)
|:---:|
|Figura 12: nuevo paso Copy Artifacts |

Configúre este paso como en la imagen a continuación:

![ghpages-copyconf](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-13-copyconf.png)
|:---:|
|Figura 13: configuración del paso Copy artifacts |

Agregue otro paso de tipo "Shell" o "Comando de windows" según sistema operativo y copie los siguientes comandos:

`git add .`

`git commit -m "Update from Jenkins"` (El mensaje del commit lo puede definir usted)

![ghpages-commit](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-14-commit.png)
|:---:|
|Figura 14: comandos para el commit |

Finalmente, agregue una "Post-build action" de tipo "Git publisher" y configúrela de esta forma:

![ghpages-gitpush](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-15-gitpublisher.png)
|:---:|
|Figura 15: configuración del Git Publisher |

Debe prestar atención a los nombres de la rama a publicar y del repositorio de destino. Estos fueron los nombres que se definieron más arriba en la configuración del Git de la tarea.

### Enlance entre las dos tareas

Regrese a la primera tarea y agregue una "Post-build action" de tipo "Build other projects". Allí escriba y seleccione el nombre que le asignó a la segunda tarea.

![ghpages-postbuildtarea1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-16-postbuiltarea1.png)
|:---:|
|Figura 16: Post-build action de la tarea 1 |

### Ejecución

Ahora, cuando se ejecute la tarea que genera la documentación, automáticamente después se ejecutara la tarea que se encarga de publicar la documentación en GitHub Pages.

La ejecución de esta última tarea debería verse así:

![ghpages-postbuildtarea1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-17-ejecucionpush.png)
|:---:|
|Figura 17: ejecución de la tarea que publica la documentación|

Después de esto, la documentación estará disponible en su repositorio y, unos minutos después, disponible en el link de GitHub Pages de su repositorio.

![ghpages-gitpush](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/compodoc-18-githubpushkenkins.png)
|:---:|
|Figura 18: documentación publicada por Jenkins en GitHub|

**Nota**: el push no va a funcionar si no hay cambios, así que no se puede probar varias veces hacer push si no hay ningún cambio