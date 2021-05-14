# Objetivo

El objetivo de “Employex” es poder ofrecer una alternativa para hacer frente a la situación de pandemia que estamos viviendo. Para esto, la aplicación permitirá que los usuarios se registren para ofrecer sus servicios a la comunidad dentro del esta. De igual forma, permitirá que especifica su servicio, la preparación que tiene y, de ser el caso, podrá agregar su CV (Curriculum Vitae). De igual forma, si algún otro usuario está interesado podrá consultar el perfil de prestador del servicio para posteriormente, si así lo desea, ponerse en contacto con él. Todo lo anterior con el fin de poder darse a conocer sin la necesidad de salir de casa, ofreciendo sus habilidades a través de la aplicación en cuestión. 

# Situación actual
Como se mencionó antes, actualmente nos enfrentamos a una situación complicada derivada del confinamiento. Dicha situación implica no sólo un desafío para el sector salud, sino también para el sector económico. Muchas personas han perdido sus empleos y por situaciones personales tal vez no pueden salir a ofrecer sus servicios de puerta en puerta. Esto provoca que personas que tal vez estén en busca de esos servicios no lleguen a encontrarlos. Por tal motivo se ha buscado una solución que ponga en contacto a trabajadores independientes, como a organizaciones que podrían contratar a dichos trabajadores, sin necesidad de poner su salud en riesgo.

# Necesidades identificadas
## `Usuario independiente`
* Registrar su información general, así como, educativa, certificaciones, experiencia laboral y demás secciones de interés para su presentación ante * posibles contratistas.
* Adjuntar archivos que respalden o complementen su información.
* Ofertar trabajo para otros usuarios.
* Aplicar para ofertas de trabajo de otros usuarios.
* Visualizar quienes aplican para las ofertas de trabajo publicadas, así como aceptarlos o rechazarlos.
* Ver el perfil de otros usuarios para conocer su información y preparación.

## `Usuario organización`
* Registrar su información general para darse a conocer antes los demás usuarios.
* Adjuntar archivos que respalden o complementen su información.
* Ofertar trabajo para otros usuarios.
* Visualizar quienes aplican para las ofertas de trabajo publicadas, así como aceptarlos o rechazarlos.
* Contactar con clientes interesados.
* Ver el perfil de otros usuarios para conocer su información y preparación.

# Unidad administrativa solicitante e involucrados
| **Unidad administrativa solicitante**| **Involucrados en la solicitud** |
| :-------------|:-----------|
| Universidad Veracruzana, Facultad Estadística e Informática. | Omar Baltazar Islas: Diseñador de UX/UI, analista y programador.
| |Ricardo Ruíz Alarcón: Diseñador de software, analista y programador.|

# Restricciones
| **Identificador**| **Descripción** |
| :-------------|:-----------|
| RESTRIC-1 | Deberá estar compuesta por tres capas: servicios, negocio y datos.
| RESTRIC-2 | La capa de servicios deberá incluir servicios RESTful y RPC.
| RESTRIC-3 | La capa de datos deberá hacer uso de al menos una base de datos relacional o NoSQL.
| RESTRIC-4 | Deberá desplegarse utilizando contenedores.
| RESTRIC-5 | Deberá estar implementado en un lenguaje de programación diferente a la aplicación de cliente rico.

# `Requerimientos funcionales`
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

# `Requerimientos no funcionales`
| **Identificador**| **Descripción** |
| :-------------|:-----------|
| RNF-1 | **Seguridad:** 1. Habla de ataques al sistema.
| RNF-2 | **Desempeño:** Habla de eventos arribando al sistema, cuánta comunicación es necesaria entre componentes, que funcionalidad ha sido asignada a cada componente y como son asignados los recursos compartidos
| RNF-3 | **Disponibilidad:** Habla de fallas de un sistema
| RNF-4 | **Usabilidad:** Habla de facilidad de uso del sistema

# Fechas de elaboración y actualizaciones
| Responsable | Versión | Fecha | Descripción |
| ------------- | ------------- | ------------- | ------------- |
| Omar Baltazar Islas | 2.0 | 13/05/2021 | Segunda versión de visión del proyecto. |

# Firmas de Elaboración, Revisión y Autorización
## Elaboración
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Omar Baltazar Islas | Integrante del equipo| N/A |

## Revisión
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Ricardo Ruíz Alarcón | Integrante del equipo| N/A |

## Autorización
| Nombre | Puesto | Firma |
| ------------- | ------------- | ------------- |
| Ricardo Ruíz Alarcón | Integrante del equipo| N/A |