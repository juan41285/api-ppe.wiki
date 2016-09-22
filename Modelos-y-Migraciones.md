Los modelos y migraciones se encargan de convertir las tablas de bases de datos en objetos y migrar el comportamiento de las mismas a tablas sql. 

Para conocer más leer:
* ORM
* ELOCUENT Laravel
* MIGRACIONES laravel
* Convenciones de laravel 

Para nuestro proyecto:
* Como primera instancia definiremos los campos de la base de datos, las tablas y las relaciones de nuestros datos en papel o documento compartidos que nos servirán de ayuda para crear los modelos.

* Dentro de la carpeta app crearemos en singular y con la primer letra en mayusculas el nombre de las tablas punto php
* Dentro de cada archivo crearemos el siguiente código:

   `<?php  namespace App;
     use Illuminate\Database\Eloquent\Model;
       class Nombredelatabla extends Model
             {	
           //	
    }`
* Para leer mas sobre las migraciones Y relaciones leer: 
<http://laraveles.com/docs/5.0/eloquent>
<http://laraveles.com/docs/5.0/eloquent#relationships>
<https://laravel.com/docs/master/eloquent#eloquent-model-conventions>
**TENER EN CUENTA QUE LUMEN AGREGA POR DEFECTO LA FECHA DE CREACION Y MODIFICACION ASI QUE NO ES NECESARIO AGREGARLAS AL MOMENTO DE MODELAR LAS TABLAS. ADEMAS EL ID SOLO DEBE LLAMARSE ID**