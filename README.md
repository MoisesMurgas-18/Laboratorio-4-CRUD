# Laboratorio #3 – CRUD con Laravel

## Universidad Tecnológica de Panamá
**Facultad de Ingeniería de Sistemas Computacionales**  
**Campus Víctor Levi Sasso**  
**Asignatura:** Desarrollo de Software VII  
**Instructora:** Ing. Irina Fong  
**Estudiante:** Moises MUrgas  
**Correo:** moises.murgas@utp.ac.pa
**Curso:** 1GS132  
**Fecha de ejecución del laboratorio:** 28/04/2026  

---

## Descripción del laboratorio

El presente laboratorio consistió en la implementación de un CRUD rápido en Laravel para la gestión de productos. Durante el desarrollo se creó el modelo `Product`, su migración correspondiente, la conexión con la base de datos y posteriormente se utilizó un generador CRUD para producir automáticamente controladores, vistas, rutas y clases auxiliares.

Además, se configuró la interfaz visual con Bootstrap para facilitar la visualización del módulo y se verificó el funcionamiento completo de las operaciones de crear, listar, editar y eliminar registros en la tabla `products`.

---

## Objetivos

- Comprender el proceso de creación de un CRUD en Laravel.
- Aplicar el uso de migraciones para la construcción de tablas.
- Configurar un modelo Eloquent con asignación masiva.
- Utilizar herramientas que permiten generar CRUD de forma rápida.
- Verificar el funcionamiento de las operaciones básicas sobre una tabla de productos.

---

## Requisitos previos

Para realizar el laboratorio fue necesario contar con:

- PHP 8.0 o superior
- Composer
- Laravel Installer
- Node.js y npm
- WampServer
- Apache
- MySQL / MariaDB
- phpMyAdmin
- Visual Studio Code
- Navegador web

---

## Introducción a la arquitectura MVC en Laravel

Laravel utiliza la arquitectura **Modelo Vista Controlador (MVC)** para organizar el desarrollo de aplicaciones web.

### Modelos
Los modelos representan la interacción con la base de datos. En este laboratorio se creó el modelo `Product`, encargado de trabajar con la tabla `products`.

### Vistas
Las vistas corresponden a la parte visual del sistema. En este laboratorio se generaron automáticamente vistas para listar, crear, editar y mostrar productos.

### Controladores
Los controladores manejan la lógica de la aplicación. En este caso, el `ProductController` administra las operaciones CRUD sobre los productos.

### Rutas
Las rutas definen las URL del sistema. Para este laboratorio se generaron rutas tipo resource que permiten acceder a todas las funciones CRUD del módulo.

---

## Configuración inicial del entorno

Antes de ejecutar las migraciones, se verificó el archivo `.env` para definir la conexión con la base de datos. La guía también indica que debe revisarse esta parte antes de correr migraciones. :contentReference[oaicite:1]{index=1}

Configuración utilizada:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=lab_crud
DB_USERNAME=root
DB_PASSWORD=

## Corrección del error típico de longitud de cadena

Durante el laboratorio se consideró la posible aparición del error de longitud máxima en MySQL. Para evitarlo, se configuró el archivo AppServiceProvider.php con la longitud por defecto de 191 caracteres, tal como se muestra en la guía.

use Illuminate\Support\Facades\Schema;

public function boot(): void
{
    Schema::defaultStringLength(191);
}

## Creación del modelo y migración

Para crear el modelo Product junto con su migración se utilizó el siguiente comando:

php artisan make:model Product -m

La migración fue adaptada para que la tabla products contuviera los siguientes campos:

id
description
price
stock
timestamps

Ejemplo de estructura utilizada:

$table->id();
$table->string('description');
$table->double('price', 8, 2);
$table->integer('stock');
$table->timestamps();

## Configuración del modelo Product

Para permitir la asignación masiva de atributos se utilizó la propiedad $fillable, la cual es explicada en la guía como parte importante de la seguridad en Laravel.

protected $fillable = [
    'description',
    'price',
    'stock',
];

Esto permitió registrar y actualizar productos utilizando únicamente esos campos.

## Comandos utilizados durante el laboratorio

La secuencia de comandos utilizada fue la siguiente:

laravel new lab_crud
php artisan make:model Product -m
php artisan config:clear
php artisan migrate
composer require ibex/crud-generator --dev
php artisan vendor:publish --tag=crud
php artisan make:crud products
composer require laravel/ui --dev
npm install
npm run dev
php artisan route:list
php artisan serve

Estos comandos permitieron crear el proyecto, generar el modelo y la migración, instalar el generador CRUD, generar automáticamente el módulo products, compilar los recursos del frontend y levantar el sistema en el navegador.

## Migraciones ejecutadas

Para crear las tablas necesarias se ejecutó el comando:

php artisan migrate

Este comando permitió crear la tabla products junto con las demás tablas necesarias del sistema.

La guía también menciona otros comandos relacionados con migraciones, como:

php artisan migrate
php artisan migrate:fresh
php artisan migrate:rollback

Cada uno se utiliza según la necesidad de crear, recrear o revertir cambios en la base de datos.

## Generación automática del CRUD

Para generar rápidamente el CRUD de productos se utilizó el paquete ibex/crud-generator, siguiendo el flujo mostrado en la guía: instalar el paquete, publicar sus archivos y ejecutar el generador.

Comandos utilizados:

composer require ibex/crud-generator --dev
php artisan vendor:publish --tag=crud
php artisan make:crud products

Como resultado, el sistema generó automáticamente:

Controlador
Modelo
Clases de solicitud
Vistas
Layout
Rutas necesarias para el recurso

## Rutas del CRUD

La guía explica el uso de las rutas resource para administrar el CRUD.

En este laboratorio se utilizó la siguiente ruta:

use App\Http\Controllers\ProductController;
Route::resource('products', ProductController::class);

Esta definición permitió generar automáticamente rutas para:

GET /products
GET /products/create
POST /products
GET /products/{product}
GET /products/{product}/edit
PUT/PATCH /products/{product}
DELETE /products/{product}

Para verificar las rutas se utilizó:

php artisan route:list

## Resultado obtenido

Como resultado del laboratorio se logró implementar correctamente un CRUD funcional para la gestión de productos en Laravel. El sistema permitió visualizar el listado de productos, registrar nuevos productos, editar información existente y eliminar registros.

También se comprobó que los datos se almacenaban correctamente en la tabla products dentro de la base de datos MySQL, lo cual confirmó el correcto funcionamiento de la conexión con phpMyAdmin y del módulo CRUD generado.

## Dificultades encontradas y soluciones aplicadas
    1. Error por nombre del proyecto

    Al intentar crear el proyecto se utilizó un nombre con espacios, lo que generó un error en Laravel.
    Solución: se creó el proyecto usando un nombre sin espacios, como lab_crud.

    2. Posible error de longitud de clave en MySQL

    La guía advertía sobre errores relacionados con la longitud de cadenas en migraciones.
    Solución: se configuró Schema::defaultStringLength(191); en AppServiceProvider.php.

    3. Configuración del entorno

    Fue necesario verificar correctamente el archivo .env antes de migrar la base de datos.
    Solución: se configuró la base de datos lab_crud con MySQL en WampServer y phpMyAdmin.

    4. Generación del CRUD

    Durante la generación del CRUD, el sistema detectó que el modelo ya existía.
    Solución: se aceptó su sobreescritura para permitir que el generador completara correctamente la estructura del CRUD.

    5. Dependencias visuales del frontend

    El generador indicó que era necesario compilar los recursos del frontend.
    Solución: se ejecutaron npm install y npm run dev para habilitar correctamente Bootstrap y la interfaz visual.

## Respaldo de la base de datos

Como parte del laboratorio, se generó un respaldo de la base de datos utilizada en el proyecto.

Archivo incluido:
backup_lab_crud.sql

## Conclusión

El desarrollo de este laboratorio permitió comprender de manera práctica cómo construir un CRUD en Laravel utilizando herramientas que agilizan su implementación. A través de este ejercicio se reforzó el uso de modelos, migraciones, rutas resource, vistas, controladores y conexión con la base de datos.

Además, la experiencia permitió reconocer la importancia de configurar adecuadamente el entorno, prevenir errores comunes y validar el funcionamiento completo del sistema mediante pruebas de creación, edición, visualización y eliminación de productos.