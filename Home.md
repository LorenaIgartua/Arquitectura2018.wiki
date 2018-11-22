# ARQUITECTURAS WEB - TUDAI 2018
## TRABAJO PRACTICO ESPECIAL
### Introduccion
Conforme lo requerido, debiamos desarrollar un sistema que ayude a asignar evaluadores a los trabajos enviados a un congreso. Estas asignaciones tenian limitaciones, tales como que el evaluador designado debia haber declarado conocimiento en todos los temas del trabajo, especificados en sus palabras claves. Para el caso de los posters, bastaba que el evaluador tenga conocimiento en uno de los temas del poster, o sea, en una de las palabras clave. A su vez, se debe controlar que el evaluador designado no coincida con alguno de los autores del trabajo, o alguno de sus compañeros de trabajo. Se debia definir e implementar las clases que modelen el sistema y su persistencia. Con eso en funcionamiento, debiamos exponer los servicios implementados mediante una interfaz REST.




### Desarrollo
Tecnologias y Patrones usados
Como punto de partida, definimos las entidades que ibamos a necesitar, y sus atributos. Determinadas las entidades, se aplico el esquema ORM para su persistencia, utilizando como proveedor JPA a Hivernete. La Base de Datos que utilizamos es MySQL. A su vez, y considerando el uso del patron de diseño DAO para aislar la aplicación de la tecnología de persistencia Java subyacente (Hivernete). El esquema de la aplicacion es este:

![cuadro esquema entrega 1](https://github.com/LorenaIgartua/Arquitectura2018/blob/master/images/arquit1.png)
# 

A este esquema, y conforme se requirio para la segunda etapa del proyecto, debiamos agregar nuevas tecnologias, para convertir la aplicacion a un servicio web, indicando a Apache Tomcat como nuestro ServletContainer, y agregamos una interfaz REST que satisfaga los servicios implementados, usando Jersey. El esquema de la aplicacion es este:

