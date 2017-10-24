# SimpleRestApi

Simple Rest Api es una Api de PHP para ayudar al desarrollo de una aplicación PHP orientada a objetos, modular y con acceso a base de datos. 

## Requerimientos

* XAMMP

## Pasos de instalación

Bajarse el proyecto y descomprimirlo dentro de `httdocs` de un XAMMP

## Configuración

Para configurar la base de datos modificar el archivo `api/database.json` con los accesos de conexión a una base de datos MySql

## Arquitectura

La **SimpleRestApi** cuenta con una arquitectura simple de carpetas

- **`api/`** Contiene la aplicación. *Es privada para el cliente.*
  - **`controller/`** Contiene los controladores de la aplicación.
  - **`core/RestApi.php`** Clase principal de funcionamiento de la API. *Modificar con precaución.*
  - **`db/`** Clases de ayuda para Base de Datos.
    - **`DbController.php`** Contiene métodos estáticos para facilitar la consultas a la base de datos.
    - **`Model.php`** Clase abstracta de la cuales deberían extender los modelos.
  - **`model/`** Carpeta donde se definen los modelos.
  - **`routes/`** Carpeta donde se definen las rutas.
  - **`database.json`** Archivo de configuración con la base de Datos.
- **`js/RestApi.js`** Métodos útiles para realizar llamadas REST a la api desde el cliente.
- **`.htaccess`** Configuración de redirección de rutas.

## Carga automática de clases

Para que la carga automática de clases funcione correctamente se deben seguir los siguientes recaudos.

* Una clase por archivo `.php`
* El nombre de la clase tiene que ser el **mismo** que el nombre del archivo *(sin la exención)*
* El nombre del namespace de la clase tiene que se igual a la ruta de carpetas dentro de la `api/`

#### Por ejemplo
En el archivo `api/model/Product.php` debe contener:

```php
<?php

namespace model;

public class Product{

/*...*/
```

Y dentro de `api/controller/ProductController.php`

```php
<?php

namespace controller;

use model\Product;

public class ProductController{

  public function create($data){
     $prod = new Product();
     /*...*/
```

## Creación de servicios

Para definir servicios REST se deber crear un archivo php de rutas dentro de la carpeta `api/routes` por ejemplo `api/routes/product.php`.

> Los archivos de rutas son de los pocos que no se definen como clases por que se concideran de configuración.

Por el funcionamiento interno de la **SimpleRestApi** toda las rutas de los servicios REST deben empezar con `/api/`...

El archivo de rutas es el encargado de *mapear* una convinación de **URL** y **Metodo de HTTP** con una funcionalidad determinada.

Los métodos HTTP disponibles son:

* get
* post
* put
* delete

#### Ejemplos

##### Ejemplo1 : Hola mundo

```php
$RestApi->get('/api/sayHi',function (){
   return "Hola mundo";
});
```

Haciendo un *GET* a `/api/sayHi` retorna:

```json
{"msg":"Hola mundo"}
```



