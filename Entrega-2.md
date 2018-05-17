# Casos de Uso:

* ### Editar publicación

Permitirle al usuario editar una publicación que haya realizado anteriomente. El usuario debe entrar a la página de información de la publicación a editar y selecciona el botón "Editar". El sitema le mostrara un formulario con la información actual de la publicación precargada. El usuario realiza los cambios que considere y selecciona el botón "Guardar". El sistema le muestra una pantalla notificando que la edición fue exitosa y lo redirecciona a la página de información de la publicación. También tiene la opción de cancelar la edición y volver a la página de información de la publicación si selecciona el botón "Cancelar".

* ### Eliminar publicación

Permitirle al usuario eliminar una publicación que haya realizado anteriomente. El usuario debe entrar a la página de información de la publicación a eliminar y selecciona el botón "Eliminar". El sistema le muestra una pantalla notificando que la eliminación fue exitosa y lo redirecciona a la página principal.

* ### Implementación del Log in (Auth0 con Google)

Se implemento un servicio de login que le permite al usuario utilizar su cuenta de Google para autenticarse en el sistema. El potencial usuario selecciona el botón de "Iniciar sesión". El sistema le muestra una pantalla de log in. El potencial usuario tiene dos opciones, seleccionar el botón "REGISTRARTE" el cual le abrirá un formulario que le solicita un email válido y una contraseña de más de 5 caracteres; o la segunda opción de seleccionar el botón "ENTRAR CON GOOGLE", en la cual el sistema de autenticación de Google le solicitara su email y su contraseña. Finalizada cualquiera de las dos opciones el sistema redirecciona al usuario registrado a la página principal con su sesión ya iniciada.

* ### Posibilidad de sacar fotos con el dispositivo

Agregar la funcionalidad de sacar una foto con el dispositivo al momento de llenar el formulario de "Nueva Publicación", esto permitira que el usuario pueda sacar una foto de la mascota sin la nececidad de tenerla almacenada previamente. Cuando el usuario está en la página de "Nueva Publicación", al momento de cargar una imagen selecciona el botón con el ícono de la cámara. El sistema le pedirá permiso para acceder a la cámara del dispositivo (si es que el usuario no se lo había otorgado anteriormente). El usuario toma la foto y acepta. El sistema lo redirige a la página de "Nueva Publicacón" y le mostrará la imagen que tomo en la parte superior de la página.

<img src="https://github.com/IgnacioLamandia/MascotApp/blob/branch1/doc/Entrega2/CU-Entrega2.png">

# Modelo:

<img src="https://github.com/IgnacioLamandia/MascotApp/blob/branch1/doc/Entrega2/UML-Entrega2.png">