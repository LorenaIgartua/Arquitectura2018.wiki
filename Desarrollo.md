### Desarrollo
Tecnologias y Patrones usados
Como punto de partida, definimos las entidades que ibamos a necesitar, y sus atributos. Determinadas las entidades, se aplico el esquema ORM para su persistencia, utilizando como proveedor JPA a Hivernete. La Base de Datos que utilizamos es MySQL. A su vez, y considerando el uso del patron de diseño DAO para aislar la aplicación de la tecnología de persistencia Java subyacente (Hivernete). El esquema de la aplicacion es este:

![cuadro esquema entrega 1](https://github.com/LorenaIgartua/Arquitectura2018/blob/master/images/arquit1.png)
# 

A este esquema, y conforme se requirio para la segunda etapa del proyecto, debiamos agregar nuevas tecnologias, para convertir la aplicacion a un servicio web, indicando a Apache Tomcat como nuestro ServletContainer, y agregamos una interfaz REST que satisfaga los servicios implementados, usando Jersey. El esquema de la aplicacion es este:

![esquema entrega 2](https://github.com/LorenaIgartua/Arquitectura2018/blob/master/images/arquit2.png)

Esto implico desarrollar mas clases y mas servicios, denominados RESTController, uno para cada entidad definida.

