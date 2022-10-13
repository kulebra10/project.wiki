En este apartado veremos los pasos a seguir para la consulta de las llamadas a los distintos WS expuestos.

Para acceder a la consola de servicios podemos acceder desde Flexcloud ([Flexcloud](http://flexcloud.ejiedes.net/flextree/)) para cada entorno:

![imagen](https://user-images.githubusercontent.com/114173136/194361954-c1c487ec-b5fb-4666-9440-1a0d795156d9.png)

Una vez dentro únicamente nos interesan estas dos pestañas:

![imagen](https://user-images.githubusercontent.com/114173136/194362393-9e8f0a28-415e-444b-b382-aa3820e00ea0.png)

## Catálogo 
Aquí podremos buscar cualquier servicio por su nombre principalmente, aunque tendremos más criterios de filtrado que podremos aplicar:

![imagen](https://user-images.githubusercontent.com/114173136/194362869-3c57d293-6872-4f32-9119-a3550786cb50.png)

Una vez aplicado un filtro y obtenido resultado, nos aparecerán los diferentes contextos para los que ha sido expuesto el servicio. Esta solicitud de exposición la solicita el responsable de cada proyecto a través de un documento detallado provisto por EJIE:

![imagen](https://user-images.githubusercontent.com/114173136/194363404-1be5aa50-511e-484c-a422-61ec8ef8b19b.png)

Haciendo doble click en alguno de los resultados devueltos veremos el detalle del servicio, donde lo que nos interesa es la url del descriptor del servicio (WSDL) que usaremos para hacer pruebas desde nuestra aplicación de testing de servicios como p.e el SoapUI

![imagen](https://user-images.githubusercontent.com/114173136/195530715-b264604c-9021-4318-9735-5dc6aad3f9c7.png)

Haciendo click en la url veremos el XML del descriptor con las operaciones disponibles del mismo y resto de información:

![imagen](https://user-images.githubusercontent.com/114173136/195531172-ad67e2da-3b29-4582-b81e-450388ac3233.png)

## Trazas

Dentro de este apartado veremos las trazas de todas las consultas realizadas a los servicios. Pudiendo filtrar por diferentes criterios donde principalmente filtraremos por nombre de servicio que estamos probando:

![imagen](https://user-images.githubusercontent.com/114173136/195531680-fcfb7808-eb26-4fc0-b270-e048c1dc7959.png)

Nos aparecerá un listado con todas las consultas realizadas al servicio en cuestión ordenadas por hora, viendo si ha ido bien o mal (aspa roja o check verde).
Si hacemos doble click sobre una consulta accedemos al detalle de la misma. Para poder ver el detalle de la traza, nuestro servicio tiene que tener habilitado la traza técnica que nos aparecerá a la derecha de los resultados en color verde:

![imagen](https://user-images.githubusercontent.com/114173136/195534639-9b78771f-e68f-4626-9bf8-f2a21bd7c1dc.png)

En el caso de no tener habilitada la traza técnica no podremos ver el resultado de la consulta (petición y respuesta), para que nos lo habiliten deberemos ponernos en contacto con nuestro responsable de EJIE para tramitar la petición.

Una vez hemos comprobado que tenemos la traza técnica habilitada, haciendo click en una consulta al servicio veremos el XML de la petición entrante al servicio y la respuesta del mismo, pudiendo comprobar la información devuelta:

![imagen](https://user-images.githubusercontent.com/114173136/195535187-da979363-edc6-4274-9a75-a69665fb8199.png)

Es recomendable copiar el XML y pegarlo en un editor de texto avanzado como Visual Studio Code o Notepad++, para ver la información formateada y más clara de un vistazo.
