# `Branching `y `Merging`
## Branch
En general, una rama de desarrollo es una bifurcación del estado del código que crea un nuevo camino para la evolución de este. Puede ir en paralelo a otras ramas que se pueden generar.

## Merge
El hacer merge es prácticamente un complemento del `branching `ya que este nos permite volver a unir las ramas con una principal, no obstante, debemos tener cuidado ya que de haber conflictos entre las ramas deberemos solucionarlos de forma manual.

## `Branching`/`Merging `en integración continua
Un enfoque para la integración continua podría ser que cuando un desarrollador intente subir su código a la única línea principal, el servidor de integración continua intente compilar su código con el que ya hay en la línea principal y ejecutar los tests. Si todo es un éxito, el código se subirá correctamente al control de versiones, y si no, el desarrollador tendrá que solucionar los errores. Aquí es cuando entran en juego los beneficios de `branching `y `merging`, ya que con esto no entorpece el trabajo de los demás miembros.
