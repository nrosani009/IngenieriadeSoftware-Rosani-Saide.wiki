# ADD Iteración 1: Definición de la estructura macro y arquitectura de referencia de Trotamundos

## Paso 1: Revisar entradas (*Review Inputs*)

Antes de iniciar la primera iteración de diseño, se consolidan y revisan los *Architectural Drivers* que guiarán las decisiones fundamentales del sistema Trotamundos.

### Propósito del diseño (*Design Purpose*)

Definir la arquitectura de alto nivel del sistema Trotamundos. Al tratarse de un desarrollo desde cero (*Greenfield*), se busca establecer una estructura macro sólida, escalable y desacoplada que responda a las necesidades operativas iniciales del negocio y facilite su evolución futura.

### Requerimientos funcionales primarios (*Primary Functionality - UC*)

Se identifican los casos de uso con mayor impacto en la estructura del sistema y la preocupación arquitectónica de establecer su estructura inicial (CRN-01).

El sistema deberá permitir registrar reservas de viajes de forma manual o automática. En el modo manual, el usuario podrá cargar sus reservas desde cualquier página web. En el modo automático, las reservas se identificarán mediante la lectura de correos electrónicos clave. En ambos casos, el sistema se conectará con las API de terceros correspondientes para obtener información adicional y completar los detalles de cada reserva.

- **UC-01:** Importación y centralización automática de reservas mediante la lectura de correos electrónicos y la integración con las API de aerolíneas, hoteles, alquiler de vehículos, trenes y autobuses.
- **UC-02:** Permitir a los usuarios crear, modificar y eliminar reservas manualmente desde el panel de la aplicación.
- **UC-03:** Agrupación automática de reservas asociadas a un mismo viaje y archivado o eliminación automática una vez finalizado.

### Escenarios de atributos de calidad primarios (*Quality Attributes - QA*)

- **QA-01:** Los cambios en las reservas deberán reflejarse en la aplicación en menos de 5 minutos desde su notificación por parte del proveedor externo.
- **QA-02:** Tiempo de respuesta de la plataforma web inferior a 800 ms para las operaciones habituales.
- **QA-04:** Disponibilidad global del sistema del 99,99 % mensual, con un máximo aproximado de 5 minutos de inactividad no planificada por mes.
- **QA-05:** El sistema deberá soportar hasta 15 millones de cuentas registradas, 2 millones de usuarios activos semanales y picos de demanda durante contingencias de viaje.

### Restricciones (*Constraints - CON*)

- **CON-01 (Plataforma SaaS/Cloud):** Despliegue nativo en infraestructura de nube pública para garantizar el alcance y la operación global.
- **CON-02 (APIs heterogéneas de terceros):** Obligación de consumir e integrarse con sistemas externos sobre los cuales no se posee control directo ni garantía de latencia.
- **CON-03 (Enfoque Spec-Driven Development):** Uso estricto de especificaciones y contratos de API (OpenAPI/gRPC) tanto para el diseño como para la construcción del prototipo.

### Preocupaciones arquitectónicas (*Architectural Concerns - CRN*)

- **CRN-01 (Estructura Greenfield):** Definir la estructura general inicial y la organización macro del sistema al tratarse de un desarrollo desde cero.
- **CRN-02 (Aislamiento analítico):** Desacoplar el procesamiento pesado del módulo analítico para evitar que degrade la latencia de las consultas de los usuarios en la interfaz.

## Paso 2: Establecer objetivo de la iteración

El objetivo de esta iteración es definir la arquitectura de alto nivel de Trotamundos, seleccionando una arquitectura de referencia y estableciendo los principales componentes, sus responsabilidades y mecanismos de comunicación.

Se busca construir una base sólida, escalable y desacoplada que permita satisfacer los requerimientos funcionales y atributos de calidad prioritarios, contemplando la integración con servicios externos, la centralización y actualización de reservas, la disponibilidad continua y la capacidad de respuesta ante picos de demanda.

Asimismo, se pretende establecer una estructura que facilite el mantenimiento, la incorporación de nuevas funcionalidades y la evolución del sistema a medida que crezca el negocio.

## Paso 3: Elegir elementos a refinar

Al tratarse del inicio del proyecto, el elemento a diseñar es la arquitectura base de Trotamundos, estableciendo una estructura modular, adaptable y escalable que permita incorporar nuevas funcionalidades y responder al crecimiento futuro del sistema.

## Paso 4: Elegir conceptos de diseño que satisfagan los Drivers

- **API Gateway + OAuth 2.0:** Se selecciona para centralizar el acceso (*Ingress & Auth*) desde la aplicación móvil y la plataforma web, resolviendo los requerimientos de seguridad y latencia inicial (QA-02, QA-06 y QA-07).

- **Arquitectura orientada a eventos (*Event Broker*):** Se elige implementar una cola de mensajes (Kafka/RabbitMQ) para soportar picos masivos de carga (QA-05) y desacoplar la experiencia del usuario, permitiendo que el procesamiento de reservas se complete en menos de 5 minutos (QA-01).

- **Anti-Corruption Layer (ACL) / Adaptador:** Se aplica para interactuar de forma controlada con las API de agencias externas (CON-02), aislando el dominio interno de los formatos y particularidades de los sistemas de terceros.

- **Separación operacional y analítica (ETL/CDC):** Se decide dividir la base de datos transaccional (OLTP) del almacén de análisis (OLAP) mediante un pipeline asíncrono (CRN-02), evitando que las consultas analíticas degraden el rendimiento de la interfaz de usuario (UC-05).

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

- **Capa de Clientes (Frontend):** Compuesta por la aplicación móvil y la plataforma web, responsables de renderizar el panel de viajes.

- **OAuth 2.0 / API Gateway:** Enruta de forma segura las peticiones desde el frontend hacia los servicios internos.

- **Módulo de Ingesta de Reservas:** Ejecuta el escáner automático de correos (*whitelist*) y la integración con *webhooks* externos, enviando los datos crudos hacia la cola de mensajes.

- **Queue / Event Broker (Asíncrono):** Recibe eventos de alta concurrencia y los distribuye sin bloquear los hilos de ejecución principales.

- **Servicio de Integración y Ciclo de Vida:** Procesa los mensajes del broker, utilizando el adaptador/ACL para interactuar con las API de las agencias externas.

- **Servicio de Gestión de Reservas:** Expone las operaciones CRUD hacia la interfaz de usuario para permitir la manipulación manual de los itinerarios, conectándose a la base de datos transaccional de lectura y escritura (OLTP).

- **Pipeline ETL / CDC (Asíncrono):** Replica los datos transaccionales de forma constante hacia el almacén de análisis o *Data Warehouse* (OLAP).

![Iteracion_1](https://drive.google.com/file/d/1I4ybIigrsQMI6_XA-z2QfeTHWUWtAA9a/view?usp=drive_link)

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Esbozo de vista

Se elabora un diagrama de componentes y conectores estratificado en tres niveles: Clientes, Servicios/Procesamiento y Datos/Analítica. Estos niveles se conectan verticalmente a través del API Gateway y el pipeline ETL, y horizontalmente mediante el Event Broker.

### Registro de decisión (ADR-001)

**Decisión:** Adopción de una arquitectura de microservicios particionada por colas de eventos (Kafka/RabbitMQ) y almacenamiento dual (OLTP/OLAP).

**Consecuencia positiva:** Mayor resiliencia ante picos de tráfico.

**Consecuencia negativa:** Alta complejidad operativa para mantener la sincronización de datos entre bases.

## Paso 7: Analizar el diseño y revisar el objetivo

La separación entre el **Módulo de Ingesta** y el **Servicio de Gestión** a través del broker cumple con el objetivo de desacoplar la carga intensiva y mejorar la capacidad de procesamiento asíncrono (QA-01 y QA-04).

El diseño de la capa de datos mediante el pipeline ETL garantiza que el equipo de analítica (UC-05) trabaje en un entorno aislado, cumpliendo con la directiva CRN-02.

La estructura global (CRN-01) queda formalizada y lista para la Iteración 2, donde se deberá refinar el funcionamiento interno del Módulo de Ingesta y del Event Broker.