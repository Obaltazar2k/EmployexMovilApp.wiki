# Información previa
| Información | Descripción |
| ------------- | ------------- |
| **Propósito de la solución tecnológica** | El objetivo de esta solución tecnológica es brindar una tecnología que pueda registrar usuario para poder encontrar trabajo, consultar dudas sobre un sector, tener publicaciones que tengan que ver con algún trabajo y resulten útiles para otras personas, o si el usuario es entrevistador y reclutador de alguna empresa, que este pueda encontrar al candidato adecuado. |
| **Alcance** | En líneas muy generales el objetivo específico es desarrollar un sistema distribuido con alcance a usuarios que requieran o se presenten como un trabajador el cual pueda contar con un expediente o curriculum ante una o varias ofertas de trabajo |
| **Términos y definiciones** | Este sistema debe implementar los arquetipos de aplicación para una Aplicación de servicios (API) y para una Aplicación de cliente rico |
| **Referencias necesarias** | Las referencias necesarias se encuentran en el apartado de documentación soporte mas adelante así como en la wiki de este repositorio |

# Requerimientos específicos 
## `Requerimientos funcionales`
| **Identificador**| **Descripción** |
| :-------------|:-----------|
| RF-1 | El usuario deberá poder registrarse en el sistema y seleccionar entre 2 tipos de usuario (Independiente u Organización).
| RF-2 | El usuario deberá poder verificar su registro por correo electrónico.
| RF-3 | El usuario podrá modificar los datos de su perfil en todo momento, incluyendo la foto de perfil.
| RF-4 | El usuario Independiente podrá crear secciones de interés en su perfil a las cuales podrá añadir archivos.
| RF-5 | Los dos usuarios pueden publicar ofertas de trabajo que incluyan archivos.
| RF-6 | Solo el usuario Independiente podrá aplicar para Ofertas de trabajo publicadas.
| RF-7 | Los usuarios podrán consultar los perfiles de otros.
| RF-8 | El sistema deberá contabilizar y mostrar un reporte de cuántas veces ha sido visitado un perfil de usuario.
| RF-9 | Si un usuario publica una Oferta de trabajo, el usuario que publicó la oferta podrá consultar la lista de usuarios independientes interesados en aplicar para dicha oferta.
| RF-10 | El usuario Independiente deberá poder seleccionar aptitudes predeterminadas del sistema en las cuales encaje su perfil.
| RF-11 | El usuario podrá seleccionar etiquetas de áreas laborales predeterminadas del sistema para incluir en sus Ofertas de trabajo.
| RF-12 | El perfil del usuario Organización debe mostrar las aptitudes más solicitadas en los usuarios contratados.
| RF-13 | El perfil del usuario Independiente deberá mostrar las veces que ha sido de interés para una Oferta de trabajo.
| RF-14 | El usuario que realice una Oferta de trabajo deberá poder aceptar o no a un aplicante.

## `Requerimientos no funcionales`
| **Identificador**| **Descripción** |
| :-------------|:-----------|
| RNF-1 | **Seguridad:** 1. Habla de ataques al sistema.
| RNF-2 | **Desempeño:** Habla de eventos arribando al sistema, cuánta comunicación es necesaria entre componentes, que funcionalidad ha sido asignada a cada componente y como son asignados los recursos compartidos
| RNF-3 | **Disponibilidad:** Habla de fallas de un sistema
| RNF-4 | **Usabilidad:** Habla de facilidad de uso del sistema

# Documentación soporte 
| Documento de soporte | Identificación | Descripción | Ubicación en repositorio |
| ------------- | ------------- | ------------- | ------------- |
| Documento de visión | DST-01 | Descripción general de la necesidad y surgimiento del sistema. | N/A |
| Diagrama conceptual | DST-03 | Diagrama que muestra los componentes de la solución con base en los requerimientos funcionales, incluyendo todas las acciones, secuencias, entradas, salidas, interfaces y asociaciones para la solución tecnológica | N/A |
| Arquitectura tecnológica | DST-06 | Lista detallada de los requisitos específicos de la solución para ser considerados dentro de la arquitectura, tanto su funcionalidad, hardware y software. | N/A |
| Documento de diseño | DST-08 | Descripción del diseño funcional, diagrama de clases, diagramas de secuencia, diagramas de estado, diagramas de actividades, diagramas de estructuras de datos y de cualquier artefacto incluido en el diseño del sistema. | N/A |

# Fechas de elaboración y actualizaciones
| Responsable | Versión | Fecha | Descripción |
| ------------- | ------------- | ------------- | ------------- |
| Ricardo Ruíz Alarcón | 1.0 | 19/02/2021 | Primer detalle de especificación de requerimientos. |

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