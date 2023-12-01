# Bienvenido a la Wiki del proyecto Git.Gud de ISW 2023-2!

![logo](https://github.com/ElMaikina/utfsm-isw/assets/73317745/3d4599f4-48d3-4060-b7f4-e1d06b5f40e4)


**Integrantes:**
* Jesús Escanilla 202073570-0
* Miguel Soto 	201973623-K 
* Vicente Alvear 202073558-1

## Información clave del proyecto:
* [Objetivo y criterios de éxito](https://github.com/ElMaikina/utfsm-isw/wiki/Objetivo-y-Criterios-de-%C3%89xito)
* [Requisitos del proyecto](https://github.com/ElMaikina/utfsm-isw/wiki/Requerimientos)
* [Actores relevantes del proyecto](https://github.com/ElMaikina/utfsm-isw/wiki/Actores-Relevantes)
* [Principales riesgos del proyecto](https://github.com/ElMaikina/utfsm-isw/wiki/Riesgos)

### Diagramas:

* [Diagrama de contexto](https://github.com/ElMaikina/utfsm-isw/wiki/Diagrama-de-Contexto)
* [Modelo de Dominio](https://github.com/ElMaikina/utfsm-isw/wiki/Modelo-de-Dominio) 
* [Diagrama de Secuencia HU1](https://github.com/ElMaikina/utfsm-isw/wiki/Diagrama-de-Secuencia-Historia-de-Usuario-1-(Inspector-Municipal))
* [Diagrama de Secuencia HU2](https://github.com/ElMaikina/utfsm-isw/wiki/Diagrama-de-Secuencia-Historia-de-Usuario-2-(Secretario-Municipal))

### Hito 3

* Se actualizó el README.md para contener todas las instrucciones de ejecución.
* Adición de un requisito extra funcional.
* Creación de dos diagramas de secuencia, uno para la HU implementada y otro para la HU a implementar.
* Reparación del Diagrama de Contexto.
* FrontEnd _dockerizado_, se puede cargar con el tutorial en la carpeta del repositorio.
* Adición de capturas que muestran el funcionamiento del proyecto.
* API Postman pública.
* Adición de medidas de mitigación de riesgos.
* La próxima historia de usuario a desarrollar será la de Municipalidad. Ésta se relaciona con la HU realizada debido a que pide lo ingresado.


### Hito 4

Diseño
* Se agrego el actor relevante 'Infractor' en la lista de actores de relevantes y en el diagrama de contexto, ambos actualizados en  la wiki (feedback de la presentación)
* En POSTMAN se han documentado los servicios pedidos de la api con sus propósitos y verbos.
* El resto de modelos de diseño no requieren ser modificados



Código
* Aplicación completa dockerizada como es pedido, revisar README
* Se ha conectado frontend con backend, y a través de app.js se puede acceder a las 3 historias de usuario
* Existe una carpeta en el backend llamada settingdupes, que tiene un settings.py para docker y para local(si se necesita). (default es docker)
* Desde el backend se pueden acceder a todas las views y modelos creados para implementar las HU restantes.
* HU de  mostrar infractores funciona apropiadamente, con la consola es apreciable como llega la información directamente desde la API rest.
* HU de 'Agregar infracción' y de 'Filtrar infracción' aún presentan complicaciones. Si bien no están tan desarrolladas o "bonitas" las HU, con la apliación dockerizada completamente y todas las views de API REST creadas, el desarrollo de aquí en adelante es muy directo.

### Hito 5
#### Correcciones
* Modificación del _Modelo de Dominio_ para adaptarse a los modelos de django.
* Publicación de los casos de prueba en la Wiki.
#### Avances
* Implementación de la HU #3 (Inspector Municipal).
* Implementación de la HU #4 (Ingreso de Usuario).
* _Dockerización_ de los cambios. Disclaimer: recordar borrar _imágenes_ y _containers_ antes de probar los cambios.


### Hito 6

* Se implementó HU 5. Ahora tiene la etiqueta de "completada"
* Se confeccionó informe de los resultados obtenidos con los casos de prueba (se añadieron 6 más)
* Se elaboró Video (https://youtu.be/6wOjvA1xdtk) resumiendo la aplicación realizada, con todas las HU funcionales
