Welcome to the MISW4202-202414-Grupo017 wiki!
# MISW4202-202414-Grupo017 - Arquitectura Ágiles de Software - Wiki

## Semana 1

### ARS Requisitos de Calidad

|              Integrantes del equipo               |   
| ----------------------------------|
| Javier Darío Fajardo Rodriguez            |
| Margarita villafañe                       |
| Andrés Rentería                           |
| Joyce Blanco Romero                       |


### Requisitos de Calidad
                                                                                                                                                                                                                          |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Gestor que atiende la llamada.     | 
| Estímulo    | Solicitud de consulta de la vista 360 con el número de identificación del usuario.      | 
| Artefacto    | Sistema AB Call.    | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    |  Correcta vista 360 con el resumen de los productos y servicios del usuario.      | 
| Medida de la Respuesta    | Disponibilidad del 99,99 de productos y servicios, resumen de actividad en las redes sociales del usuario.     |

| ID: EC002: Latencia | Título:Consulta de información del Cliente  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Gestor que atiende la llamada.    | 
| Estímulo    | Solicitud de consulta de la vista 360 con el número de identificación del usuario.      | 
| Artefacto    | Sistema AB Call.     | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Correcta vista 360 con el resumen de los productos y servicios del usuario.      | 
| Medida de la Respuesta    | La carga de toda esta información debe ocurrir en menos de 1.5 segundos bajo alta demanda a partir del momento en el que el usuario da su número de identificación.     |

| ID: EC003: Seguridad | Título: Creacion de cliente según su categorización  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Gestor que atiende la llamada.    | 
| Estímulo    | Solicitud de creación de cliente de acuerdo al tipo. |
| Artefacto    | Sistema AB Call.    | 
| Ambiente    | Operación normal con tráfico moderado.     |  
| Respuesta    | Guardar la información del cliente según la clasificación de este. |
| Medida de la Respuesta    | Seguridad de la información grata rizar el cliente que no será reproducida o compartida. |

| ID: EC004: Latencia | Título:Recepción de llamadas.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    |  Gestor que atiende la llamada.    | 
| Estímulo    | Contestación de las llamadas. | 
| Artefacto    | Sistema AB Call.      | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Gestión de la llamada en el sistema. |
| Medida de la Respuesta    |  Recepción de 100 en aproximadamente 1 minuto pero debe estar en la capacidad de recibir 500 llamadas por minuto pese a carga aumentada.  |

| ID: EC005: Latencia | Título: Recepción de PQRs por email automáticamente.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Aplicación de gestión de correos unido a un sistema automático de recepción de emails.     | 
| Estímulo    | Llegada del correo de PQR. | 
| Artefacto    | Sistema AB Call.      | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Gestión de la llamada en el sistema. |
| Medida de la Respuesta    |  El procesamiento del email se debe realizar en menos de 0.5 segundo pese haya alta demanda.  |


| ID: EC006: Disponibilidad | Título:Recepción de llamadas.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    |  Gestor que atiende la llamada.    | 
| Estímulo    | Contestación de las llamadas. | 
| Artefacto    | Sistema AB Call.      | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Gestión de la llamada en el sistema. |
| Medida de la Respuesta    |  ABCall debe garantizar una alta disponibilidad 7x24x365 en todos los canales de comunicación posibles.  |

| ID: EC007: Latencia | Título: Generación de facturación.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Usuario o Cliente.    | 
| Estímulo    | Solicitud de la generación de facturación.     | 
| Artefacto    | Sistema AB Call.     | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Generación exitosa de facturación con la mensualidad y cargos adicionales.     | 
| Medida de la Respuesta    |  El detalle de la facturación debe mostrarse en menos de 2 segundos inclusive cuando haya alta demanda. |



| ID: EC008: Latencia | Título: Titulo:Búsqueda de audio o video.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Gestor que atiende la llamada.     | 
| Estímulo    | Realizar la búsqueda de un audio o video en el sistema.    | 
| Artefacto    | Sistema AB Call.     | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Se muestra el resultado de la búsqueda de el o los audios o videos. |
| Medida de la Respuesta    | El resultado del audio o video debe mostrarse en menos de 2 segundos inclusive cuando haya alta demanda |

| ID: EC009: Disponibilidad | Título: Generación de facturación.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Usuario o Cliente.    | 
| Estímulo    | Solicitud de la generación de facturación.     | 
| Artefacto    | Sistema AB Call.     | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Generación exitosa de facturación con la mensualidad y cargos adicionales.     | 
| Medida de la Respuesta    |  Disponibilidad del 99,99 del total de incidentes reportados desde el último corte y hasta el momento de la solicitud. Así como el subtotal adeudado por cada canal.  |

| ID: EC010: Latencia | Título: Titulo:Generación de informes con el filtro deseado.  |                                                                                                                                                                                                                                                     |
|-------|--------------------------------------|------------------------------------------------|
| Fuente    | Usuario o Cliente.    | 
| Estímulo    | Solicitud de generación de informe con el filtro deseado.     | 
| Artefacto    | Sistema AB Call.      | 
| Ambiente    | Operación normal con tráfico moderado.     | 
| Respuesta    | Generación exitosa del informe con los filtros aplicados. |
| Medida de la Respuesta    | Procesar 50 reportes por minuto pero se debe poder generar 100 reportes por minuto por periodos de un 30 minutos. |

### Historias de usuario seleccionadas: iteración 1

| Identificador          | Nombre       | Resumen     | 
|------------------------|--------------|-------------|
|[HU01] | Consultar información del Cliente. | Como gestor que atiende la llamada cuando realice una solicitud de consulta de la vista 360 con el número de identificación del usuario dado que el sistema opera normalmente quiero ver una correcta vista 360 con el resumen de los productos y servicios del usuario para identificar el tipo de usuario en la clasificación correspondiente Esto debe mostrar el 99,99 % . |    
|[HU02] | Consultar información del Cliente. | Como gestor que atiende la llamada cuando realice una solicitud de consulta de la vista 360 con el número de identificación del usuario dado que el sistema opera normalmente quiero ver una correcta vista 360 con el resumen de los productos y servicios del usuario para identificar el tipo de usuario en la clasificación correspondiente Esto debe suceder debe ocurrir en menos de 1.5 segundos. | 
|[HU03] | Crear de cliente según su categorización. | Como gestor que atiende la llamada cuando realice una solicitud de creación de cliente con los datos requeridos, dado que el sistema opera normalmente quiero que el sistema AB Call este en la capacidad de guardar la información de cada uno de los usuarios del cliente para garantizar la seguridad de la información Esto debe suceder con el fin de garantizar la seguridad e integridad de los datos. |
|[HU04] | Gestionar la recepción de llamadas. | Como sistema AB Call cuando atienda una llamada, dado que el sistema opera normalmente, quiero que el sistema AB Call realice la recepción de llamadas en altos picos de atencion para garantizar al usuario la atención en altas cargas. Esto debe suceder recibiendo 100 llamadas en aproximadamente 1 minuto pero debe estar en la capacidad de recibir 500 llamadas por minuto. |    
|[HU05] | Gestionar la recepción de llamadas. | Como sistema AB Call cuando atienda una llamada, dado que el sistema opera normalmente, quiero que el sistema AB Call realice la recepción de llamadas sin limites de horario para garantizar al usuario la atención en todo momento. Esto debe suceder garantizando una alta disponibilidad 7x24x365 en la recepción de llamdas. |  
|[HU06] | Recepción de PQRs por email automáticamente. | Como sistema de gestión de correos automatizado cuando lleguen correos de PQRs, dado que el sistema opera normalmente, quiero que el sistema AB Call procese de manera automática para que estos correos no sean gestionados por el gestor . Esto debe suceder en menos de 0.5 segundos. |  
|[HU07] | Generar Facturación. | Como Cliente cuando genere la facturación, dado que el sistema opera normalmente, quiero que el sistema AB Call genere los cálculos por tipo de canal, el total de incidentes reportados para que el cliente conozca el subtotal adeudado por cada canal. Esto debe suceder en menos de 2 segundos. |  
|[HU08] | Recepción de PQRs por email automáticamente. | Como Cliente cuando genere la facturación, dado que el sistema opera normalmente, quiero que el sistema AB Call genere los cálculos por tipo de canal, el total de incidentes reportados para que el cliente conozca Esto debe suceder en menos de 2 segundos. |  