# ADD Iteración 1: Definición de la estructura macro y arquitectura de referencia de Trotamundos

## Paso 1: Revisar entradas (Review Inputs)

Antes de iniciar la primera iteración de diseño, se consolidan los **Architectural Drivers** que orientan las decisiones fundamentales de Trotamundos.

### Propósito del diseño (Design Purpose)

Definir la arquitectura de alto nivel de Trotamundos. Al tratarse de un desarrollo desde cero (*greenfield*), se busca establecer una estructura macro escalable, desacoplada y evolutiva que responda a las necesidades iniciales del negocio.

### Requerimientos funcionales primarios (Primary Functionality - UC)

El sistema debe permitir registrar reservas de viajes de manera manual desde el panel o automáticamente a partir de correos y datos de proveedores externos. La integración con las API de terceros permite obtener y actualizar la información de las reservas.

- **UC-01 (Ingesta de reservas):** Importación y centralización automática de reservas mediante la lectura de correos electrónicos y la integración con API de aerolíneas, hoteles, alquiler de vehículos, trenes y autobuses.
- **UC-02 (Gestión manual):** Creación, modificación y eliminación de reservas manualmente desde el panel de la aplicación.
- **UC-03 (Ciclo de vida de reservas):** Agrupación automática de reservas asociadas a un mismo viaje y archivado o eliminación automática al finalizar.

También se considera **UC-05 (Analítica de datos)** como driver asociado a la separación conceptual entre las cargas transaccionales y analíticas, que se profundizará en la Iteración 2.

### Escenarios de atributos de calidad primarios (Quality Attributes - QA)

- **QA-01 (Sincronización):** Reflejar los cambios en las reservas en menos de 5 minutos desde la notificación del proveedor externo.
- **QA-02 (Rendimiento web):** Mantener tiempos de respuesta inferiores a 800 ms en las operaciones habituales de la plataforma web.
- **QA-04 (Disponibilidad):** Alcanzar una disponibilidad mensual objetivo del 99,99 %, equivalente a aproximadamente 5 minutos de inactividad no planificada por mes.
- **QA-05 (Escalabilidad):** Soportar 15 millones de cuentas registradas, 2 millones de usuarios activos semanales y picos de demanda durante contingencias de viaje.

### Restricciones (Constraints - CON)

- **CON-01 (Plataforma SaaS/Cloud):** Desplegar el sistema sobre infraestructura de nube pública.
- **CON-02 (API heterogéneas de terceros):** Integrarse con proveedores externos cuyos contratos, tiempos de respuesta y disponibilidad no están bajo el control de Trotamundos.
- **CON-03 (Spec-Driven Development):** Basar el diseño y el prototipo en especificaciones y contratos de API explícitos, como OpenAPI o gRPC, según corresponda.

### Preocupaciones arquitectónicas (Architectural Concerns - CRN)

- **CRN-01 (Estructura Greenfield):** Definir la descomposición macro, los elementos iniciales y sus responsabilidades.
- **CRN-02 (Aislamiento analítico):** Separar el procesamiento analítico pesado de las operaciones de la interfaz para reducir la interferencia con su rendimiento.

## Paso 2: Establecer objetivo de la iteración

Definir la arquitectura de alto nivel, seleccionando una arquitectura de referencia y estableciendo los principales componentes, sus responsabilidades y mecanismos de comunicación. La estructura debe favorecer la integración con proveedores externos, la centralización y actualización de reservas, la disponibilidad, la escalabilidad y la evolución futura. Estos atributos son **objetivos de diseño que aún requieren validación**, no resultados medidos.

## Paso 3: Elegir elementos a refinar

Al ser la primera iteración del proyecto, se selecciona **la arquitectura base de Trotamundos** como elemento a diseñar. Se establece su organización en clientes, acceso, servicios y procesamiento, persistencia transaccional y una futura capa de analítica, que será refinada en las iteraciones siguientes.

## Paso 4: Evaluación y selección de alternativas arquitectónicas

Se evalúan alternativas considerando su impacto sobre los drivers prioritarios, la complejidad operativa y la capacidad de evolución:

- **Arquitectura de aplicación:** frente a un monolito modular, se adopta una **arquitectura de microservicios**, para separar responsabilidades y permitir su evolución y escalado independientes. La decisión queda registrada en [ADR-001](../blob/main/docs/adr/ADR-001-microservicios.md).
- **Acceso desde clientes:** frente al acceso directo a cada microservicio, se adopta un **API Gateway como punto de entrada lógico**, que centraliza el enrutamiento y los controles comunes de acceso. Se registra en [ADR-002](../blob/main/docs/adr/ADR-002-api-gateway.md).
- **Comunicación entre ingesta y procesamiento:** frente a un flujo REST exclusivamente síncrono y a una plataforma de streaming con Kafka, se selecciona **mensajería asíncrona mediante RabbitMQ**. Esta alternativa permite desacoplar productores y consumidores y absorber variaciones transitorias de carga. Se registra en [ADR-003](../blob/main/docs/adr/ADR-003-event-broker.md).
- **Integración y analítica:** se identifican conceptualmente adaptadores/ACL para los proveedores externos y la separación OLTP/OLAP mediante CDC. No se presentan como decisiones completamente refinadas en esta primera iteración: la capa de datos se desarrollará en la **Iteración 2** ([ADR-004](../blob/main/docs/adr/ADR-004-oltp-olap-cdc.md)) y la integración B2B se abordará en la **Iteración 3** ([ADR-005](../blob/main/docs/adr/ADR-005-acl-adaptadores.md)).

Las alternativas seleccionadas equilibran desacoplamiento, rendimiento, escalabilidad y mantenibilidad frente a mayor complejidad de despliegue, comunicación y operación.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

Se identifican los siguientes elementos de la arquitectura propuesta:

- **Capa de Clientes (Frontend):** aplicación móvil y plataforma web que presentan el panel de viajes.
- **API Gateway y acceso mediante OAuth 2.0:** punto de entrada que enruta solicitudes y centraliza controles comunes de acceso; los detalles de identidad y autorización se refinan posteriormente.
- **Balanceador de Carga (Load Balancer):** distribuye tráfico entre instancias de servicios y utiliza *health checks* para detectar instancias no disponibles.
- **Módulo de Ingesta de Reservas:** detecta correos relevantes mediante filtros o listas permitidas (*whitelists*) y recibe actualizaciones mediante *webhooks*, enviando información para su procesamiento asíncrono.
- **Queue / Event Broker (RabbitMQ):** recibe mensajes y los distribuye entre consumidores sin bloquear las operaciones interactivas principales.
- **Servicio de Integración y Ciclo de Vida:** consume mensajes, procesa actualizaciones y organiza el ciclo de vida de las reservas; contempla interacción con adaptadores de proveedores.
- **Servicio de Gestión de Reservas:** expone operaciones CRUD para la interfaz y accede a la base OLTP de lectura y escritura.
- **Escalado horizontal y autoscaling:** se propone ejecutar varias instancias de los servicios críticos, preferentemente sin estado (*stateless*), y ajustar su capacidad según la carga.
- **Base de Datos OLTP con replicación y failover:** persiste reservas e itinerarios; se contempla una instancia primaria con réplicas y mecanismos de recuperación ante fallas.
- **Pipeline ETL/CDC y almacén OLAP:** componentes inicialmente identificados para trasladar cambios transaccionales a un entorno analítico separado. Su mecanismo específico se define en la Iteración 2.

Los contratos de API y eventos deben especificarse de forma explícita bajo CON-03. La identificación de los componentes no implica que ya estén desplegados ni que se hayan verificado sus métricas.

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Vista de componentes y conectores (C&C)

La vista organiza conceptualmente la arquitectura en tres niveles: **Clientes**, **Servicios/Procesamiento** y **Datos/Analítica**. Los clientes acceden a los servicios a través del API Gateway; las operaciones de ingesta se desacoplan mediante RabbitMQ; los servicios de reservas persisten en OLTP; y el flujo CDC/ETL hacia OLAP se incorpora como elemento conceptual pendiente de refinamiento.

![Diagrama de Iteración 1](https://drive.google.com/file/d/1dpQVa06HtrMe-zi2BVIz6tLbs0VB-n2u/view?usp=drive_link)

### Vista de despliegue
![Diagrama de Iteración 1.2](https://drive.google.com/file/d/1cEeWB4YJly2GZv5Gq7SOgYt2sCkZzCUk/view?usp=drive_link)
Se propone una asignación conceptual sobre infraestructura de nube pública (AWS Cloud), con API Gateway, balanceador de carga, instancias escalables de los servicios de reservas e integración, RabbitMQ, adaptadores externos y base OLTP con réplica. También se representa el flujo CDC/ETL hacia OLAP, que se profundiza en la Iteración 2. Se distinguen solicitudes HTTPS/REST, mensajería asíncrona y captura de cambios. **Es una vista propuesta de diseño, no evidencia de despliegue operativo.**

### Registro de decisiones arquitectónicas

| ADR | Decisión | Alcance |
| --- | --- | --- |
| [ADR-001](../blob/main/docs/adr/ADR-001-microservicios.md) | Arquitectura de microservicios | Estructura macro del sistema |
| [ADR-002](../blob/main/docs/adr/ADR-002-api-gateway.md) | API Gateway | Punto de entrada para web y móvil |
| [ADR-003](../blob/main/docs/adr/ADR-003-event-broker.md) | Comunicación asíncrona con RabbitMQ | Desacoplamiento de ingesta y procesamiento |
| [ADR-004](../blob/main/docs/adr/ADR-004-oltp-olap-cdc.md) | Separación OLTP/OLAP por CDC | Se profundiza en la Iteración 2 |

**Consecuencias positivas:** separación de responsabilidades, capacidad potencial de absorber picos, despliegue y escalado independientes, y base para aislar cargas analíticas.

**Consecuencias negativas:** mayor complejidad operativa, necesidad de gestionar fallas y consistencia en la comunicación entre servicios, y costos de infraestructura y observabilidad.

## Paso 7: Analizar el diseño y revisar el objetivo

### Verificación frente a drivers, métricas y restricciones

| Driver | Estado del diseño | Validación pendiente |
| --- | --- | --- |
| **QA-01 — Sincronización en menos de 5 minutos** | Abordado mediante RabbitMQ y consumidores asíncronos | Medir latencia de recepción, cola, procesamiento y actualización bajo carga |
| **QA-02 — Respuesta web inferior a 800 ms** | Abordado mediante API Gateway, balanceo y separación de servicios | Medir respuesta extremo a extremo en operaciones representativas |
| **QA-04 — Disponibilidad mensual del 99,99 %** | Abordado mediante balanceo, *health checks* y propuesta de replicación/failover | Evaluar recuperación ante fallas y tiempo de indisponibilidad |
| **QA-05 — Escalabilidad** | Abordado mediante colas y escalado horizontal/autoscaling propuesto | Definir umbrales y realizar pruebas de carga y picos de tráfico |
| **CON-02 — Interoperabilidad con terceros** | Considerado mediante adaptadores/ACL, a refinar en la Iteración 3 | Verificar contratos e integración ante cambios de proveedores |
| **CRN-02 / UC-05 — Separación OLTP/OLAP** | Establecida conceptualmente, con refinamiento en la Iteración 2 | Medir interferencia sobre OLTP, latencia de CDC y consultas analíticas |
| **CRN-01 — Estructura Greenfield** | Resuelta a nivel de descomposición macro | Corroborar trazabilidad entre vistas, ADR y contratos |

### Riesgos residuales y trade-offs

- **Aislamiento analítico relativo:** la separación OLTP/OLAP reduce la interferencia de consultas, pero el agente CDC continúa accediendo al registro transaccional (WAL/binlog). El entorno analítico incorpora consistencia eventual.
- **Complejidad de infraestructura distribuida:** microservicios, broker, balanceadores y replicación requieren configuración, monitoreo y manejo coordinado de fallas.
- **Picos de carga no validados:** RabbitMQ y autoscaling son mecanismos propuestos, pero no garantizan por sí solos los tiempos de actualización, disponibilidad o rendimiento.

### Brechas abiertas para las siguientes iteraciones

La Iteración 1 define la estructura macro, el acceso y el desacoplamiento entre ingesta y procesamiento. Permanecen pendientes de refinamiento el subsistema analítico (Iteración 2), las integraciones y mecanismos de seguridad/resiliencia frente a terceros (Iteración 3), y la distribución global y la optimización móvil (Iteración 4). Además, la definición detallada de contratos, políticas de escalado y validación mediante prototipo debe abordarse según el alcance de la implementación.

**Conclusión de la iteración:** se ha establecido una arquitectura de referencia y las principales decisiones estructurales. El objetivo se considera **cumplido a nivel de diseño conceptual**, con atributos de calidad y comportamiento operativo **pendientes de validación**.
