# `Diagrama de contexto`
Este diagrama define los límites entre el sistema y su ambiente, mostrando las entidades que interactúan con él. Es una vista de alto nivel del sistema.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/ContextDiagram.png)

## `Vista de casos de uso`
## Diagrama uml de casos de uso - Usuario independiente
A continuación se muestra el diagrama de casos de uso representado por los requerimientos funcionales previamente listados para el usuario independiente.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/Independiente%20Use%20Cases.png)

## Diagrama uml de casos de uso - Usuario organización
A continuación se muestra el diagrama de casos de uso representado por los requerimientos funcionales previamente listados para el usuario organización.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/Organizacion%20Use%20Cases.png)

# `Diagrama uml de clases`
A continuación se muestra el diagrama de clases que describe la estructura estática del sistema mostrando las clases del sistema, sus atributos, operaciones (o métodos), y las relaciones entre los objetos.

Básicamente muestra la estructura de los usuarios en relación con las ofertas de trabajo.
Debido a que el usuario independiente es quien puede agregar información sobre sí mismo, es él quien tiene relación con estos objetos.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/ModeloDominio.jpg)

# `Vista física`
![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/Physical%20View.png)

# `Vista de despliegue`
A continuación se muestra el diagrama de despliegue utilizado para visualizar los procesadores / nodos / dispositivos de hardware del sistema, la comunicación entre ellos y la ubicación de los archivos de software en ese hardware.

La API será almacenada dentro de un contenedor docker, el cual se encontrará corriendo en un servidor Ubuntu. Este mismo servidor ubuntu contendrá otro contenedor con la base de datos MySQL. Esta base de datos será consumida por el API, concretamente por el componente Peewee que funciona como ORM, esto con la finalidad de evitar inyecciones SQL y un mejor desempeño del sistema.

El sistema se despliega a partir de un docker-compose que permite la creación de un contenedor en base a una imagen de MySQL y la creación del otro contenedor en base a un dockerfile ubicado en el directorio local donde se ejecuta ese docker-compose.

Como puede observarse, los clientes (sean de computadora o teléfono inteligente) pueden realizar sus peticiones al API por medio de HTTP.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/DiagramaDespliegue.png)