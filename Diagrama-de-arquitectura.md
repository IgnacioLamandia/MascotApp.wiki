# Diagrama de arquitectura

## Descripción del escenario

<p>Un usuario de la aplicación desea crear y guardar una publicación para 
que pueda ser visualizada por otros usuarios.</p>

## Actores

<p>Usuario</p>

## Secuencia de interacción entre el actor y el sistema.

###  Paso 1

El usuario selecciona Nueva publicación.

###  Paso 2

El sistema redirecciona al usuario al componente create-post y este 
muestra el formulario para crear una publicación. 

###  Paso 3

El usuario completa el formulario y selecciona aceptar. Los distintos campos
del formulario están enlazados a las variables del objeto Post en el componente.

###  Paso 4

La nueva publicación es pasada al objeto PostProvider, este se encarga de 
armar y enviar un request POST con esta publicación al servidor de la aplicación y
espera la respuesta del mismo.

###  Paso 5
 
En el lado servidor, el controlador rest PostController lee los datos enviados 
por el usuario y luego el servicio PortService se encarga de guardarlos
el la base de datos. Si todo sale bien, el controlador retorna una respuesta http
con el estado OK.

###  Paso 7
 
El provider procesa la respuesta del servidor y redirecciona al usuario al home de
la aplicacion donde se pueden visualizar todas las publicaciones. 

###  Paso 8
 
El componente home al inicializarse llama al método getAllPosts que a través del provider
envía una petición get al servidor.

###  Paso 9
 
En el lado servidor, el controlador PostController escucha la petición y a través del mismo 
el servicio PostService le pide al DAO (PostDAO) que consulte en la base de datos
todas las publicaciones y las retorne. Con los datos consultados el controlador envía su 
respuesta con el estado OK si no hubo ningún error.

###  Paso 10
 
El provider procesa la respuesta del servidor y con una función setea los datos devueltos
por el servidor en la variable posts del componente home.

###  Paso 11
 
El componente home renderiza todas las publicaciones en la vista. El usuario debería poder ver su 
publicación en la lista. 

## Diagrama de la arquitectura

![](https://github.com/IgnacioLamandia/MascotApp/blob/master/doc/caso%20de%20uso.png)

