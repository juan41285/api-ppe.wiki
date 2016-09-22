1. Instalar Laragon: Es una especie de wamp para laravel con todo lo necesario para utilizar Lumen, consola, servidor web y de base de datos, composer etc. <https://laragon.org/>
    * En laragon se guardan los proyectos en c:/laragon/wwww
    * Para acceder a los comandos de composer, artisan, etc se debe usar la consola provista en laragon

2. Instalar Lumen <https://lumen.laravel.com/>: Nosotros vamos a trabajar con la versión 5.1 ya que las versiones posteriores requieren una Version mas actualizada de mysql para ello abrimos la consola de laragon y creamos una carpeta para nuestro proyecto.
    * Una vez creada la carpeta ejecutamos git init para luego poder subir el proyecto a git
    * ejecutar composer create-project laravel/lumen=5.1 NOMBREDELACARPETACREADA

3. Habilitar funcionalidades: Lumen es un micro-framework pero viene con muchas herramientas listas para usar pero deshabilitadas. Para nuestras apis habilitaremos las siguientes funcionalidades:

     * Descomentar del archivo **app.php** de la carpeta **bootstrap** las lineas 5,22,24. DOTenv, Facades, Elocuent (buscar y leer información de estos elementos)

     * Renombrar el archivo .env.example a .env: En este archivo configuraremos los datos de acceso a mysql. PONER CLAVE A MYSQL DE LARAGON

     * Crear un string de 32 digitos y pegarlo en APP_KEY. Puede usar <http://textmechanic.com/text-tools/randomization-tools/random-string-generator/>

     * Lumen 5.1 tiene un pequeño bug con el idioma español por esto debemos crear un archivo con los mensajes en español de la siguiente manera:
          * copiar los textos de este archivo <https://github.com/caouecs/Laravel-lang/blob/master/src/es/validation.php>
          * crear una carpeta con el nombre **es** dentro de la carpeta resources y dentro de la misma un archivo **validation.php** donde pegaremos el contenido del github. Esto nos permitira que los errores de nuestra app se muestren en español
         

**Con esto estaríamos listo para comenzar a trabajar con lumen**



 
