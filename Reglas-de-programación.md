# ** Creación de Modelos **

Para crear un nuevo modelo en la app se debe seguir las siguientes recomendaciones:
* 1. Crear una migración de la tabla, para ello se debe ejecutar `php artisan make:migration {nombre de la migración}` el nombre de la migración debe tener la estructura {comando}_{nombre}_table (ejemplo create_users_table, alter_users_table) el nombre de la tabla debe ser siempre en plural, ejemplo de uso del comando `php artisan make:migration create_users_table`.
* 2. Crear el modelo ejecutando `php artisan make:model {nombre_modelo}` el nombre del modelo debe ser en singular y en PascalCase, ejemplo de uso: `php artisan make:model User`
* 3. Cada modelo debe tener un comentario donde se especifiquen sus atributos, además de que cada atributo debe tener su respectivo setter y getter como se ejemplifica en la siguiente imagen: 
![image](https://user-images.githubusercontent.com/53194376/162271573-984dc382-cdc3-470b-8bd6-a852b96c87a6.png)
![image](https://user-images.githubusercontent.com/53194376/162271624-623e0d35-e8b8-451f-b084-7d7800c74b7e.png)

Se debe tener en cuenta que los modelos solo deben ser creados en la carpeta de modelos la cual se encuentra en /app/Models así cualquier modelo de la app siempre se encontrará en esta caperta, para el caso de las migraciones estás son creadas en /database/migrations












Se emplearon el conjunto de reglas establecido por codesniffer PSR12 (https://www.php-fig.org/psr/psr-12/) para la definición de las varibles y demás elementos.

Para realizar push al repo se debe crear una rama feature/{nombre caracteristica}, bugfix/{nombre bug}, segun sea necesario.