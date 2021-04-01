# Autenticación de usuarios

Para la autenticación de usuarios se deberá realizar primero el login del usuario, y se devolverá el token de acceso.

## Login

Se debe enviar una petición POST a la url _/users/login_ en la que los parámetros de la petición serán "user" y el nombre de usuario,y "password" y su contraseña. 
Desde el servidor se responderá con un token de autorización en el json de respuesta, en el campo "token". Ese token se deberá guardar (preferiblemente en una cookie, pero puede ser en cualquier lado).

## Autorización en las peticiones

Al realizar cualquier petición referente a un usuario (mi perfil, mis reservas), o si se necesita autenticar al usuario, se realizará la petición de igual manera que antes, añadiendo una cabecera "Authorization", la cual incluirá el token. 
**NOTA:** el token está de la forma "Bearer <token>" (sin los "<" ">"), pero en backend está así también. Se utiliza así, no se debe borrar el "Bearer".