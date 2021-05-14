# Introducción
A continuación, se describirá el flujo de liberación de código que se llevará a cabo en el tiempo de trabajo de este proyecto.
Este proyecto trabaja sobre un flujo de liberación de código que ayuda al desarrollo continuo de software, que se define en un modelo de ramificación estricto diseñado en torno a las versiones y lanzamiento del proyecto, proporcionando así un marco sólido para gestionar proyectos más grandes.

Este flujo de trabajo no agrega ningún concepto o comando nuevo más allá de lo que se requiere para el flujo de trabajo de la rama de funciones. En cambio, asigna roles muy específicos a diferentes ramas y define cómo y cuándo deben interactuar. Además de las ramas de funciones, utiliza ramas individuales para preparar, mantener y registrar versiones.

# Visión general

| Rama          | ¿Protegida?| Rama base   | Descripción    |
| :-------------|:-----------|:------------|:---------------|
| `master`      | SI         | N/A         | Lo que está vivo en producción (**estable**). <br/> Se requiere una solicitud de extracción para fusionar el código en `master`. |
| `develop`     | SI         | `master`    | El último estado de desarrollo (**inestable**). |
| `feature`       | NO         | `develop`   | Funciones de vanguardia (**inestable**). Estas ramas se utilizan para cualquier característica de mantenimiento / desarrollo activo.  |
| `release-vX.Y.Z` | NO      | `develop`    | Una rama de lanzamiento temporal que sigue al control de versiones. <br/> Se requiere una solicitud de extracción para fusionar el código en cualquier rama `release-vX.Y.Z`. |
| `hotfix-*`    | NO         | `master`    | Estas son correcciones de errores contra la producción. <br/> Esta rama se debe fusionar nuevamente en el desarrollo y cualquier rama de lanzamiento. |

# Ramas de trabajo
## Rama `master` y rama `develop`
En lugar de una sola rama principal, trabajaremos en un flujo de trabajo que utiliza dos ramas para registrar el historial del proyecto. 
La rama `master` almacena el historial de versiones oficiales y la rama de `develop` sirve como rama de integración de funciones y desarrollo. También es conveniente etiquetar todas las confirmaciones en la rama `master` con un número de versión.
La rama de `develop` contendrá el historial completo del proyecto, mientras que `master` contendrá una versión abreviada. 

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/DevelopBranch.jpg)

## Rama `feature`
Cada característica y/o función nueva debe residir en su propia rama, que se puede enviar al repositorio central para respaldo / colaboración. Pero, en lugar de ramificarse fuera de `master`, las ramas de `feature` usan `develop` como su rama principal. Cuando una función está completa, se vuelve a fusionar en `develop`. Las ramas de `feature` nunca deben interactuar directamente con `master`.
Las ramas de `feature` generalmente se crean a partir de la última rama de `develop`.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/FeatureBranch.jpg)

## Rama `release`
Una vez que el `develop` ha adquirido suficientes funciones para un lanzamiento (o se acerca una fecha de lanzamiento predeterminada), se debe bifurcar una rama de `release` fuera de `develop`. La creación de esta rama inicia el siguiente ciclo de lanzamiento, por lo que no se pueden agregar nuevas características después de este punto; solo las correcciones de errores, la generación de documentación y otras tareas orientadas al lanzamiento deben ir en esta rama. Una vez que está lista para enviarse, la rama de `release` se fusiona en `master` y se etiqueta con un número de versión. Además, debe fusionarse nuevamente en `develop`, que puede haber progresado desde que se inició el lanzamiento. 

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/ReleaseBranch.jpg)

El uso de una rama dedicada para preparar lanzamientos hace posible que un equipo perfeccione el lanzamiento actual mientras otro equipo continúa trabajando en funciones para el próximo lanzamiento. También crea fases de desarrollo bien definidas (por ejemplo, es fácil decir, "Esta semana nos estamos preparando para la versión 4.0" y verlo realmente en la estructura del repositorio).

## Rama `hotfix`
Las ramas de mantenimiento o `hotfix` se utilizan para parchear rápidamente las versiones de producción. Las ramas de `hotfix` se parecen mucho a las ramas de `release` y las ramas de `feature`, excepto que se basan en master en lugar de `develop`. Esta es la única rama que debe bifurcarse directamente fuera del `master`. Tan pronto como se complete la corrección, se debe fusionar tanto en el `master` como en `develop` (o la rama de la versión actual), y el `master `debe etiquetarse con un número de versión actualizado.

![](https://github.com/Obaltazar2k/EmployexMovilApp/blob/master/Images/HotFixBranch.jpg)

Tener una línea de desarrollo dedicada a la corrección de errores permite a nuestro equipo abordar los problemas sin interrumpir el resto del flujo de trabajo o esperar el próximo ciclo de lanzamiento.

# Estructura de mensajes de `commit`
Cuando hacemos una contribución al repositorio del proyecto (commit), se requiere acompañarla de una breve explicación que sirva de guía a rasgos generales de las modificaciones realizadas. Aunque no es estrictamente código, estos mensajes que acompañan a un commit también deberían seguir unas mínimas buenas prácticas.

## Secciones del mensaje
podemos dividir en 3 secciones un mensaje: asunto, cuerpo y pie, siendo el `asunto` lo más relevante y lo único imprescindible.

| Sección | Descripción |
| ------------- | ------------- |
| `Asunto` | Breve resumen de los cambios realizados |
| `Cuerpo`| Explicación opcional más detallada que aporta contexto e información adicional |
| `Pie`| Datos opcionales como IDs de issue trackers |

### El `asunto`
Debe comenzar con letra mayúscula y terminar sin punto. No debería contener más de 50 caracteres. Esto garantiza legibilidad de cara a las herramientas que muestran los mensajes, y provoca al autor la necesidad de sintetizar de forma concisa. Por último, debe estar escrito en tiempo verbal imperativo. Por ejemplo:
* Agrega nueva dirección de campo en la entidad de usuario
* Corrige error donde el usuario no puede registrarse

### El `cuerpo`
Si el contenido y contexto del commit se puede explicar en el asunto, no es necesario incluir un cuerpo. Sin embargo, si vemos adecuado incluir más información se agrega en este apartado. Al contrario que el asunto, el contenido (cuerpo) sí termina las frases con un punto, y se pueden utilizar varias frases e incluso crear listas con guiones o asteriscos.

### El `pie`
En las últimas líneas se pueden poner referencias a los ids de los issues afectados o relacionados.