# ADD Iteración 2: Diseño de la Capa de Datos y Pipeline Analítico

> **Alcance:** refinamiento arquitectónico del subsistema de analítica de Trotamundos. Las decisiones descritas corresponden al diseño propuesto; los atributos de calidad todavía requieren validación mediante métricas y pruebas del prototipo.

## Paso 1: Revisar entradas (Review Inputs)

### Propósito del diseño (Design Purpose)

El propósito de esta segunda iteración es diseñar y refinar la arquitectura del subsistema de analítica de datos y generación de reportes, definiendo tácticas que contribuyan al rendimiento, la escalabilidad y el aislamiento de las cargas de trabajo. Se busca establecer una estrategia de almacenamiento, ingesta y procesamiento analítico desacoplada de la base de datos transaccional de Trotamundos, de modo que las consultas complejas sobre tendencias, destinos y cancelaciones no degraden significativamente las operaciones habituales del panel de viajeros.

### Requerimientos funcionales primarios (Primary Functionality - UC)

- **UC-05 — Analítica de datos:** recopilar y analizar datos sobre tendencias, destinos y cancelaciones mediante consultas analíticas complejas para generar información útil para la monetización del servicio.

### Escenarios de atributos de calidad primarios (Quality Attributes - QA)

- **QA-05 — Escalabilidad (refinamiento):** preservar la capacidad de la base operativa para atender el volumen previsto de usuarios y los picos de tráfico evitando que las consultas analíticas compitan directamente con las solicitudes transaccionales.
- **QA-06 — Privacidad:** proteger la información personal durante la extracción, transformación y almacenamiento de datos analíticos.
- **QA-09 — Rendimiento analítico:** ejecutar consultas analíticas complejas sin degradar significativamente el rendimiento del panel de viajeros.

Como atributos relacionados se consideran **QA-02** (respuesta web inferior a 800 ms), **QA-03** (FCP móvil inferior a 1,4 s) y **QA-04** (disponibilidad mensual objetivo del 99,99 %). La separación de cargas contribuye a estos objetivos, pero no demuestra por sí sola su cumplimiento.

### Restricciones (Constraints - CON)

- **CON-03 — Spec-Driven Development:** documentar las decisiones mediante ADR y definir contratos explícitos y versionados para los intercambios de datos y eventos del pipeline.

### Preocupaciones arquitectónicas (Architectural Concerns - CRN)

- **CRN-02 — Aislamiento de la analítica:** definir cómo se capturan, transforman y duplican datos transaccionales hacia un entorno analítico independiente, limitando la interferencia sobre las operaciones del sistema central.

## Paso 2: Establecer objetivo de la iteración

Diseñar el mecanismo de extracción, transformación y almacenamiento analítico que permita al equipo de datos ejecutar consultas sobre un entorno **OLAP separado** de la base **OLTP** de reservas. El objetivo es lograr independencia entre las cargas de consulta analítica y las operaciones transaccionales, reconociendo que la captura de cambios todavía depende del log de transacciones de OLTP.

## Paso 3: Elegir elementos a refinar

Se refinan los elementos incorporados conceptualmente en la Iteración 1:

- **Pipeline ETL / CDC asíncrono:** captura y propagación de cambios desde la base transaccional.
- **Almacén de análisis / Data Warehouse (OLAP):** almacenamiento y consultas para tendencias y métricas de negocio.

El refinamiento incluye las etapas intermedias de transformación, protección de datos y exposición controlada de reportes.

## Paso 4: Evaluación y selección de alternativas arquitectónicas

Se consideraron las alternativas registradas en el [ADR-004 — Separación OLTP/OLAP mediante CDC](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-004-oltp-olap-cdc.md):

| Alternativa | Ventaja principal | Limitación principal |
|---|---|---|
| **Base OLTP compartida para analítica** | Menor complejidad y acceso inmediato a los datos operativos | Las consultas complejas compiten por recursos con las operaciones de reservas |
| **Réplica de lectura OLTP** | Reduce parte de la competencia de lecturas sobre la base primaria | Mantiene un modelo orientado a transacciones y dependencia de su estructura |
| **CDC basado en logs + almacén OLAP independiente** | Separa los motores de consulta y permite adaptar los datos a necesidades analíticas | Requiere un pipeline adicional, introduce consistencia eventual y conserva cierta carga de extracción sobre OLTP |

**Alternativa elegida:** separación de datos transaccionales y analíticos mediante **Change Data Capture (CDC)** basado en logs, transformaciones asíncronas y un **Data Warehouse columnar**.

Para el diseño detallado del informe se proponen **Debezium** para capturar los cambios del log transaccional, **RabbitMQ** como broker asíncrono ya seleccionado en la Iteración 1 y **ClickHouse** como almacén analítico columnar. Estas tecnologías forman parte de la propuesta arquitectónica y requieren validación según el alcance del prototipo.

Para **QA-06** se incorpora una etapa de minimización, anonimización o seudonimización de datos antes de su almacenamiento analítico. El diseño prioriza separar el procesamiento de métricas del camino transaccional y proteger los datos personales, aceptando la mayor complejidad operativa.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

1. **Base transaccional OLTP:** almacena las operaciones habituales de reservas e itinerarios, y genera los registros de transacciones a partir de los cuales se capturan los cambios.
2. **Agente/conector CDC (Debezium):** lee los cambios registrados en el *Write-Ahead Log* (WAL) de la base OLTP, evitando realizar consultas analíticas masivas periódicas directamente sobre sus tablas.
3. **Event Broker (RabbitMQ):** desacopla la publicación y el consumo de los eventos de cambio. Corresponde a la decisión registrada en el ADR-003.
4. **Servicio de anonimización y transformación (Anonymizer & Worker):** valida, filtra, minimiza y transforma los eventos; elimina datos identificatorios innecesarios y contempla seudonimización cuando corresponda.
5. **Data Lake / Staging Storage (Raw Store):** recibe datos analíticos ya procesados, anonimizados o minimizados como almacenamiento intermedio previo a la carga analítica. El nombre *Raw Store* designa la etapa de almacenamiento, no implica conservar información personal cruda sin protección.
6. **Proceso de carga analítica (ETL/ELT Worker):** recupera los datos intermedios, aplica transformaciones adicionales y realiza la carga hacia el almacén analítico.
7. **Data Warehouse (ClickHouse / OLAP):** almacén orientado a columnas para consultas históricas, agregaciones y análisis multidimensional; el informe contempla estructuras como el esquema estrella.
8. **API de Analítica y Reportes (Analytics Query API):** expone métricas agregadas y reportes a consumidores autorizados mediante interfaces definidas.

Los eventos y sus transformaciones deberán contar con **esquemas/contratos explícitos y versionados** para reducir el impacto de cambios en el modelo operacional, conforme a **CON-03**.

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Vista de Componentes y Conectores (C&C)

El flujo lógico de la solución propuesta puede resumirse como:

**Base OLTP → Agente CDC (Debezium) → RabbitMQ → Servicio de anonimización y transformación → Data Lake / Staging → Worker ETL/ELT → ClickHouse (OLAP) → API de Analítica y Reportes**.

La captura de eventos y el procesamiento analítico se realizan de manera asíncrona respecto de las operaciones habituales del panel. La separación evita ejecutar las consultas analíticas complejas sobre el mismo motor transaccional, pero el conector CDC sigue accediendo al log de la base OLTP.

![Diagrama de Iteración 2](https://drive.google.com/uc?export=view&id=1QtqTM1rRuesa_dWQkUF0BzaPdtV_LZBc)

### Registro de decisión arquitectónica

- **[ADR-004 — Separación de datos transaccionales y analíticos mediante CDC](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-004-oltp-olap-cdc.md)** (**Aceptada**).
- **Decisión:** separar OLTP y OLAP mediante captura de cambios de logs y un pipeline asíncrono hacia un almacén analítico columnar.
- **Contexto:** recopilar métricas y tendencias sin ejecutar consultas pesadas directamente sobre la base utilizada por el panel de viajeros.
- **Consecuencias positivas:** menor competencia de consultas entre operaciones y analítica, capacidad de optimizar cada entorno y oportunidad de aplicar minimización y anonimización de datos.
- **Consecuencias negativas:** infraestructura adicional (conector, broker, procesamiento y almacenamiento), consistencia eventual, necesidad de monitorear la sincronización y sobrecarga residual del CDC sobre OLTP.

Esta iteración reutiliza **RabbitMQ**, ya registrado en [ADR-003](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-003-event-broker.md); no lo sustituye por Kafka ni modifica esa decisión.

## Paso 7: Analizar el diseño y revisar el objetivo

### Verificación de drivers y restricciones

- **QA-02, QA-03 y QA-05 — Rendimiento del frontend y escalabilidad:** **abordados arquitectónicamente, pendientes de validación**. Debezium captura cambios mediante el WAL y evita consultas periódicas intensivas sobre las tablas operativas. Se requieren pruebas para medir la sobrecarga de CDC, los tiempos de respuesta web, el FCP móvil y el comportamiento ante picos.
- **QA-09 y UC-05 — Rendimiento analítico:** **abordados arquitectónicamente, pendientes de validación**. ClickHouse permite proponer consultas agregadas sobre un almacén separado, y RabbitMQ desacopla el tránsito de eventos. Se deben medir las consultas, la latencia de sincronización y el impacto sobre OLTP.
- **QA-06 — Privacidad:** **abordado arquitectónicamente, pendiente de validación**. El pipeline contempla la eliminación de campos identificatorios y la seudonimización de identificadores mediante funciones hash con *salt*. Se debe comprobar que no persistan datos personales innecesarios en el entorno analítico y evaluar el riesgo de reidentificación.
- **CRN-02 y CON-03 — Separación y contratos:** **resueltos a nivel de diseño, pendientes de validación mediante prototipo**. Se define un pipeline separado y se prevén esquemas de eventos explícitos y versionados.

### Riesgos residuales y trade-offs

- **Aislamiento relativo:** aunque las consultas OLAP quedan en un motor separado, el conector CDC debe leer el WAL de OLTP y puede generar consumo adicional de I/O. No se afirma aislamiento físico absoluto.
- **Consistencia eventual:** las actualizaciones no aparecen instantáneamente en los reportes; debe medirse el retraso real entre captura, transformación y carga.
- **Modificaciones puntuales en ClickHouse:** un modelo columnar orientado a lecturas masivas no está pensado para actualizaciones o eliminaciones individuales frecuentes; el informe propone considerar registros analíticos *append-only* alimentados por eventos.
- **Auditoría nominal:** las investigaciones que requieran identificar usuarios no deben depender de datos analíticos anonimizados; el informe las sitúa en el entorno OLTP con controles de acceso auditados.

**Resultado de la iteración:** se definió a nivel arquitectónico una separación OLTP/OLAP y un pipeline de extracción y transformación coherente con UC-05, QA-05, QA-06, QA-09, CRN-02 y CON-03. **El cumplimiento cuantitativo de los atributos de calidad todavía no está demostrado** y deberá contrastarse con pruebas y métricas del prototipo.
