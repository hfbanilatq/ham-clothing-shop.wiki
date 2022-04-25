#  **Modelos**

Para crear un nuevo modelo en la app se debe seguir las siguientes recomendaciones:
1. Crear una migración de la tabla, para ello se debe ejecutar `php artisan make:migration {nombre de la migración}` el nombre de la migración debe tener la estructura {comando}_{nombre}_table (ejemplo create_users_table, alter_users_table) el nombre de la tabla debe ser siempre en plural, ejemplo de uso del comando `php artisan make:migration create_users_table`.
2. Crear el modelo ejecutando `php artisan make:model {nombre_modelo}` el nombre del modelo debe ser en singular y en CamelCase, ejemplo de uso: `php artisan make:model User`
3. Cada modelo debe tener un comentario donde se especifiquen sus atributos, además de que cada atributo debe tener su respectivo setter y getter como se ejemplifica en la siguiente imagen: 
![image](https://user-images.githubusercontent.com/53194376/162271573-984dc382-cdc3-470b-8bd6-a852b96c87a6.png)
![image](https://user-images.githubusercontent.com/53194376/162271624-623e0d35-e8b8-451f-b084-7d7800c74b7e.png)

Se debe tener en cuenta que los modelos solo deben ser creados en la carpeta de modelos la cual se encuentra en /app/Models así cualquier modelo de la app siempre se encontrará en esta caperta, para el caso de las migraciones estás son creadas en /database/migrations

# **Controladores**

Los controladores deben ser creados en la carpeta dentro de app/Http/Controllers, aqui se encuentran todos los controladores, si hacen parte de un módulo especifico se debe crear una carpeta, en el caso del panel de admin se tiene los controladores relacionados a este modulo allí, para crear un controlador se puede usar el siguiente comando: `php artisan make:controller {Nombre}` el nombre debe estar en CamelCase.

Los métodos dentro de los controladores debe ser bien nombrados, según las recomendaciones del Libro código Limpio, donde cada método debe ser especifico sobre lo que hace, por ejemplo si tengo mi controlador ProductoController, y tengo un método llamado mostrarObjeto, debo cambiar su nombre a mostrarProducto, o simplemente mostrar, ya que la palabra Objeto no me hace referencia a nada en especifico y puede generar confusiones para nuevos programadores.



# **Vistas**
Las vistas se deben mantener dentro de resources/views/ cada vista debe estar dentro de una subcarpeta que representa el controlador que la utlizará, ejemplo si tengo la vista para crear un producto, y mi controlador se llama ProductoController, entonces mi vista debe estar dentro de la subcarpeta producto dentro de views, así entonces yo tendría mi archivo crear.blade.php en la siguiente ruta `resources/views/producto/create.blade.php` así mismo las vistas relacionadas con el producto, como detalle, lista de productos, entre otros elementos debe estar dentro de la misma carpeta.

Las vistas no pueden contener código PHP,bajo ninguna circunstancia se debe añadir código php. Se debe seguir la sintaxis para la interpolación de datos, y uso de variables, cada que yo llame una variable de una clase que me entra por parámetro a la vista debo usar su getter especifico y no acceder a los atributos por otros medios distintos a su setter y getter.

En las vistas no pueden haber textos quedamos, todo tipo de texto se debe poner haciendo uso LANG.

Los diferentes archivos se deben encontrar bien indentados para facilitar la lectura.













Se emplearon el conjunto de reglas establecido por codesniffer PSR12 (https://www.php-fig.org/psr/psr-12/) para la definición de las varibles y demás elementos.

Para realizar push al repo se debe crear una rama feature/{nombre caracteristica}, bugfix/{nombre bug}, segun sea necesario.