# Criterios técnicos
Pendiente

# Requerimientos específicos de arquitectura
El proyecto final debe implementar los siguientes arquetipos de aplicación (Microsoft Patterns & Practices Team, 2009):
## Aplicación de servicios (API)
* Deberá está compuesta por tres capas: servicios, negocio y datos.
* La capa de servicios deberá incluir servicios RESTful y RPC vistos en Desarrollo de Sistemas en Red.
* La capa da datos deberá hacer uso de al menos una base de datos relacional o NoSQL.
* Deberá abordar los retos del desarrollo de sistemas distribuidos (heterogeneidad, apertura, manejo de fallas, concurrencia y transparencia).
* Deberá abordar los siguientes tipos de requisitos de calidad: Seguridad, desempeño, disponibilidad
* Deberá incluir pruebas para por lo menos 70% de la funcionalidad expuesta en la capa de servicios.
* Deberá demostrar el empleo de buenas prácticas de desarrollo.
* Deberá desplegarse utilizando contendores.
* Deberá justificar la elección de una distribución GNU/Linux.
* Deberá estar implementado en un lenguaje de programación diferente a la aplicación de cliente rico. 

## Aplicación de cliente rico
* Deberá estar compuesta por tres capas: Presentación, negocio y datos.
* Deberá ser un cliente de escritorio que consuma los servicios de la aplicación de servicios anteriormente descrita, tanto RESTful como RPC.
* Deberá utilizar un sistema operativo de escritorio que queda a elección del estudiante.
* Deberá incluir los medios e instrucciones para la correcta ejecución del programa.
* Deberá incluir un prototipo de baja fidelidad de la interfaz de usuario.

# Arquitecturas de solución viables
* Plataformas soportadas. 
> Es importante en recursos de plataforma, valoramos LINUX como sistema operativo para la base de datos y los servidores de comunicaciones, pero es tentativo debido a la facilidad de Windows.
* Gestores de bases de datos soportados.
> Considerando una base de datos relacional, como MySQL o SQL.
* Posibilidades y rendimiento de las comunicaciones si el sistema tiene extensión geográfica.
* Facilidades y posibilidades de las herramientas de planificación y desarrollo. 
> Valoramos aquí la curva de aprendizaje en esas herramientas, utilizando GanttProyect y Microsoft Excel para la planificación y nos encontramos en exploración de las herramientas para desarrollo a parte de Docker y Android Studio.
* Documentación técnica y de usuario disponible.
* Gestión de la seguridad.
* Internacionalización.
> Al implementarse de forma distribuida consideramos la integración multiidioma para al menos 2 idiomas en el cliente (inglés y español).
* Seguimiento de los estándares.

# Fechas de elaboración y actualizaciones
| Responsable | Versión | Fecha | Descripción |
| ------------- | ------------- | ------------- | ------------- |
| Ricardo Ruíz Alarcón | 1.0 | 04/03/2021 | Primer detalle de arquitectura tecnológica. |

# Firmas de Elaboración, Revisión y Autorización
## Elaboración
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Ricardo Ruíz Alarcón | Integrante del equipo| N/A |

## Revisión
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Omar Baltazar Islas | Integrante del equipo| N/A |

## Autorización
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Omar Baltazar Islas | Integrante del equipo| N/A |