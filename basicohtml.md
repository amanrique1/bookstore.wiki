
# HTML y CSS

|**Para realizar este tutorial por favor abra** [stackblitz](https://stackblitz.com/edit/basic-tutorial)|
|--|

HTML es un lenguaje de marcado estandarizado hipertexto Hypertext Markup Language, un sistema estandarizado para marcar archivos de texto y lograr una apariencia de fuente, color, gráficos y efectos de hipervínculos en las páginas Web.

Con las marcas (Tags) Html definimos la estructura del documento y con CSS definimos el estilo, por ejemplo;un color para el fondo, uno para el título, la font y el tamaño de la letra


## Ejemplo 1: Estructura Básica

Una vez en stackblitz ubique el archivo index.html y copie la siguiente estructura de código html.

### Código HTML

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Título de la Página</title>
</head>
<body>

<h1>Encabezado nivel 1</h1>
<p>Er zijn vele variaties van passages van Lorem Ipsum beschikbaar maar het merendeel heeft te lijden gehad van wijzigingen in een of andere vorm, door ingevoegde humor of willekeurig gekozen woorden die nog niet half geloofwaardig ogen. etc.</p>

</body>
</html>
```
La anterior estructura tiene la etiqueta raíz **html** y está dividido en dos secciones:
* Head: Contenedor con todas las etiquetas de configuración de estilos(css), archivos javascript y metadata del sitio como el título de la página y la codificación de caracteres utilizada.
* Body: Contenedor de todas las etiquetas visuales del sitio. Etiquetas como títulos, hipervínculos, imágenes, tablas, formularios, etc. 

En el mismo archivo index.html dentro de la etiqueta **<head>** adicione la etiqueta **<style>** junto con todo su contenido, tal como se muestra a continuación:

### Código CSS

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Título de la Página</title>
<style>
body {
background-color: lightyellow;
}

h1 {
color: black;
text-align: center;
}

p {
font-family: times;
font-size: 12px;
}
</style>
</head>
<body>

<h1>Encabezado nivel 1</h1>
<p>Er zijn vele variaties van passages van Lorem Ipsum beschikbaar maar het merendeel heeft te lijden gehad van wijzigingen in een of andere vorm, door ingevoegde humor of willekeurig gekozen woorden die nog niet half geloofwaardig ogen. etc.</p>

</body>
</html>
```


La sintaxis básica de CSS consiste de un conjunto de reglas donde cada una está asociada con un elemento de marcado estándar y define las propiedades (color, amaño, etc.) del elemento. Del ejemplo anterior tenemos tres reglas: una para ```body```, otra para ```h1``` y otra para ```p```.

En el ejemplo anterior todos los párrafos del documento tendrán el estilo de **font-family** igual a times y tamaño 12. Es posible hacer diferencias entre los mismos elementos definiendo un atributo llamado ```class``` de la siguiente forma:

**En el CSS:**

```
...
p {
font-family: times;
font-size: 12px;
}

p.centrado {
font-family: times;
font-size: 12px;
text-align: center
}
...
```

**En el HTML:**


```


...
<p>Er zijn vele variaties van passages van Lorem Ipsum beschikbaar maar het merendeel heeft te lijden gehad van wijzigingen in een of andere vorm, door ingevoegde humor of willekeurig gekozen woorden die nog niet half geloofwaardig ogen. etc.</p>
<p>Er zijn vele variaties van passages van Lorem Ipsum beschikbaar maar het merendeel heeft te lijden gehad van wijzigingen in een of andere vorm, door ingevoegde humor of willekeurig gekozen woorden die nog niet half geloofwaardig ogen. etc.</p>

<p class="centrado"> Lorem Ipsum komt uit de secties 1.10.32 en 1.10.33 van "de Finibus Bonorum et Malorum" (De uitersten van goed en kwaad) door Cicero, geschreven in 45 v.Chr. Dit boek is een verhandeling over de theorie der ethiek, erg populair tijdens de renaissance.</p>
...

```

Normalmente la estructura y el estilo también están separados a nivel de los archivos. Los estilos se definen en archivos ```.css``` y se incluyen en los html que los va a utilizar. Modificando el ejemplo anterior tenemos:


```<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Título de la Página</title>
<link rel="stylesheet" href="./style.css">

</head>
<body>

<h1>Encabezado nivel 1</h1>
<p>Er zijn vele variaties van passages van Lorem Ipsum beschikbaar maar het merendeel heeft te lijden gehad van wijzigingen in een of andere vorm, door ingevoegde humor of willekeurig gekozen woorden die nog niet half geloofwaardig ogen. etc.</p>
<p class="centrado"> Lorem Ipsum komt uit de secties 1.10.32 en 1.10.33 van "de Finibus Bonorum et Malorum" (De uitersten van goed en kwaad) door Cicero, geschreven in 45 v.Chr. Dit boek is een verhandeling over de theorie der ethiek, erg populair tijdens de renaissance.</p>
</body>
</html> 
```


y el archivo ```style.css```:

```
/* Styles go here */
body {
background-color: lightyellow;
}

h1 {
color: black;
text-align: center;
}

p {
font-family: times;
font-size: 12px;
}

p.centrado {
font-family: times;
font-size: 12px;
text-align: center
}
```
### Ejemplo de la solución

[Ver](https://stackblitz.com/edit/basic-tutorial-ex1)


### Desafíos

* [HTML-CSS basic 1](https://www.w3schools.com/html/exercise.asp?filename=exercise_css1)
* [HTML-CSS basic 2](https://www.w3schools.com/html/exercise.asp?filename=exercise_css5)
* [HTML-CSS basic 3](https://www.w3schools.com/html/exercise.asp?filename=exercise_css6)



## Ejemplo 2: Tablas y Grillas:

Una tabla HTML se define con la **`<table>`** etiqueta.

Cada fila de la tabla se define con la **`<tr>`** etiqueta. Un encabezado de la tabla se define con la **`<th>`** etiqueta. Por defecto, encabezados de la tabla están en negrita y centrado. 
A los datos  de cada celda/fila de la tabla se define con la **`<td>`** etiqueta.

Copiar el código en StackBlitz.

### Código HTML


```
<!DOCTYPE html>
<html>

<head>
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>
</head>

<body>
<div class="datagrid">
<table>
<thead>
<tr>
<th>header</th>
<th>header</th>
<th>header</th>
<th>header</th>
</tr>
</thead>
<tbody>
<tr>
<td>data</td>
<td>data</td>
<td>data</td>
<td>data</td>
</tr>
<tr class="alt">
<td>data</td>
<td>data</td>
<td>data</td>
<td>data</td>
</tr>
<tr>
<td>data</td>
<td>data</td>
<td>data</td>
<td>data</td>
</tr>
</tbody>
</table>
</div>
</body>

</html>
```

### Código CSS

Copiar los siguientes estilos.


```css
/* Styles go here */

.datagrid table {
border-collapse: collapse;
text-align: left;
width: 100%;
}

.datagrid {
font: normal 12px/150% Arial, Helvetica, sans-serif;
background: #fff;
overflow: hidden;
border: 1px solid #006699;
-webkit-border-radius: 3px;
-moz-border-radius: 3px;
border-radius: 3px;
}

.datagrid table td,
.datagrid table th {
padding: 3px 10px;
}

.datagrid table thead th {
background: -webkit-gradient( linear, left top, left bottom, color-stop(0.05, #006699), color-stop(1, #00557F));
background: -moz-linear-gradient( center top, #006699 5%, #00557F 100%);
filter: progid: DXImageTransform.Microsoft.gradient(startColorstr='#006699', endColorstr='#00557F');
background-color: #006699;
color: #FFFFFF;
font-size: 16px;
font-weight: bold;
border-left: 4px solid #0070A8;
}

.datagrid table thead th:first-child {
border: none;
}

.datagrid table tbody td {
color: #00496B;
border-left: 1px solid #E1EEF4;
font-size: 12px;
font-weight: normal;
}

.datagrid table tbody .alt td {
background: #E1EEF4;
color: #00496B;
}

.datagrid table tbody td:first-child {
border-left: none;
}

.datagrid table tbody tr:last-child td {
border-bottom: none;
}
```

Puede probar más ejemplos de tablas y grillas con: [http://tablestyler.com](http://tablestyler.com)

### Ejemplo de la solución
[Ver](https://stackblitz.com/edit/basic-tutorial-ex2)



### Desafíos

* [Tablas Básico-1](https://www.w3schools.com/html/exercise.asp?filename=exercise_tables4)
* [Tablas Básico-2](https://www.w3schools.com/html/exercise.asp?filename=exercise_tables6)



## Ejemplo 3: Forms

Ver en w3shools [https://www.w3schools.com/html/html_forms.asp](https://www.w3schools.com/html/html_forms.asp)



## Ejemplo 4: Bootstrap 4

Es un framework de código abierto que es desarrollado por un equipo de desarrolladores de Twitter. Sirve para construir componentes de interfaz usuario a partir de HTML, CSS, y Javascript. Contiene una serie de templates para crear botones, formas, barras de navegación y otros componentes de interfaz.

En el siguiente ejemplo tenemos una página html sin ningún estilo particular. Por favor copie el código en stackblitz para ver la página:

```html

<!DOCTYPE html>
<html>

<head>
</head>
<body>
<div>
<h2>Shopping Cart Example</h2>


<table class="table ">
<thead>
<tr>
<th>Description</th>
<th>Qty</th>
<th>Cost</th>
<th>Total</th>
<th></th>
</tr>
</thead>
<tbody>
<tr >
<td>
<input type="text " class="input-small">
</td>
<td>
<input type="number " class="input-mini">
</td>
<td>
<input type="number " class="input-mini">
</td>
<td></td>
<td><button onclick=" ">delete</button></td>
</tr>
<tr>
<td>
<button onclick=" ">add item</button>
</td>
<td></td>
<td>Total:</td>
<td></td>
</tr>
<tbody>
</table>
</div>
</body>

</html>

```

Ahora, remplazamos el tag head para agregarlos estilos de ```bootstrap```, por:

```
<head>
<head>
  <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css">
</head>
</head>
```

Finalmente, agregamos unas clases de Bootstrap a la tabla, a los botones de agregar y eliminar item, así:

Para agregar estilo de botón success y danger:
```html
<tr>
  <td>
  <button class="btn btn-danger"onclick=" ">delete</button>
  </td>
</tr>
<tr>
  <td>
  <button class="btn btn-success" onclick=" ">add item</button>
  </td>
</tr>
```

Para adicionar un estilo oscuro al encabezado de la tabla

```html
<table class="table">
<thead class="thead-dark">
...
</thead>
...
</table>
```

### Ejemplo de la solución
[Ver](https://stackblitz.com/edit/basic-tutorial-ex4)



### Si quieres profundizar respecto a maquetación css

* [¿Qué es Flex-Box?](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [¿Qué es css- grid?](https://css-tricks.com/snippets/css/complete-guide-grid/)
* [Batalla entre flex-box y css-grid](https://hackernoon.com/the-ultimate-css-battle-grid-vs-flexbox-d40da0449faf).