
# ADD Iteración 2: Diseño de la Capa de Datos y Pipeline Analítico

## Paso 1: Revisar entradas (*Review Inputs*)

### Propósito del diseño (*Design Purpose*)

El propósito de esta segunda iteración es diseñar y refinar la arquitectura del subsistema de analítica de datos y generación de reportes, definiendo las tácticas necesarias para satisfacer los atributos de calidad relacionados con el rendimiento, la escalabilidad y el aislamiento de datos.

Se busca establecer una estrategia de almacenamiento, ingesta y procesamiento analítico desacoplada de la base de datos transaccional de Trotamundos, de manera que la ejecución de consultas complejas sobre tendencias, patrones de comportamiento y cancelaciones no afecte los tiempos de respuesta de la plataforma web ni comprometa la disponibilidad global del sistema.

### Requerimientos funcionales primarios (*Primary Functionality - UC*)

- **UC-05:** Recopilación y análisis de datos sobre tendencias, destinos y cancelaciones mediante consultas analíticas complejas, con el fin de generar información útil para la monetización del servicio.

### Escenarios de atributos de calidad primarios (*Quality Attributes - QA*)

- **QA-05 (Escalabilidad - Refinamiento):** Aislar la base de datos principal para que pueda seguir soportando los 2 millones de usuarios activos y los picos de tráfico sin bloqueos.
- **QA-06 (Seguridad y Privacidad):** Proteger la información personal de los usuarios durante la extracción de datos analíticos.
- **QA-09 (Performance Analítica):** Garantizar que las consultas pesadas de monetización no afecten el rendimiento del panel de los viajeros.

### Restricciones (*Constraints - CON*)

- **CON-03 (Metodología):** Exige documentar las decisiones mediante ADRs y definir contratos claros (*Spec-Driven Development*) para la extracción de datos.

### Preocupaciones arquitectónicas (*Architectural Concerns - CRN*)

- **CRN-02 (Capa de datos y analítica):** Delimitar cómo se estructura la duplicación de datos sin degradar el sistema central.

## Paso 2: Establecer objetivo de la iteración

Diseñar el mecanismo de extracción, transformación y almacenamiento analítico que permita al equipo de datos operar de forma completamente independiente de la base de datos transaccional (OLTP).

## Paso 3: Elegir elementos a refinar

Se seleccionan los elementos instanciados conceptualmente en la primera iteración: el **Pipeline ETL / CDC (Asíncrono)** y el **Almacén de Análisis / Data Warehouse (OLAP)**.

## Paso 4: Elegir conceptos de diseño que satisfagan los Drivers

- **Patrón Change Data Capture (CDC):** Se elige para satisfacer QA-09 y QA-05. En lugar de ejecutar consultas `SELECT` masivas sobre la base de datos de los viajeros, el CDC lee directamente los logs de transacciones a nivel de disco, replicando los cambios sin consumir CPU operativa de la base principal.

- **Data Warehouse columnar:** Se selecciona para resolver UC-05. Las bases de datos orientadas a columnas están optimizadas para agregaciones masivas y lectura de tendencias, superando ampliamente a las bases documentales o relacionales estándar en tareas analíticas.

- **Táctica de enmascaramiento y anonimización de datos:** Para cumplir con QA-06 (Seguridad y Privacidad), se incorpora un paso de transformación en el pipeline que elimina la información de identificación personal (PII) antes de depositar los datos en el Data Warehouse.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

- **Agente/conector CDC (*Change Data Capture*):** Componente de extracción no bloqueante que escucha el log de transacciones (*Write-Ahead Log*) de la base de datos operativa (OLTP).

- **Servicios de anonimización y transformación (*Anonymizer & Worker*):** Proceso en segundo plano encargado de filtrar y enmascarar la información de identificación personal (PII) antes del almacenamiento analítico.

- **Data Lake / *Raw Store*:** Repositorio intermedio en la nube destinado al almacenamiento masivo de eventos analíticos crudos anonimizados.

- **Data Warehouse (Bases de datos OLAP / *Analytic DB*):** Base de datos analítica orientada a columnas, optimizada para responder consultas multidimensionales complejas mediante un esquema estrella sobre grandes volúmenes de información histórica.

- **API de Analítica y Reportes (*Analytics Query API*):** Microservicio dedicado que expone vistas agregadas y métricas de negocio de forma segura hacia los consumidores de datos autorizados.

![Iteracion_2](https://drive.google.com/uc?export=view&id=1XBvkwKUHn6zD5S4Lr4t9dWVmjkhGgOPJ)

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Esbozo de vista (*Flujo Dinámico*)

La aplicación transaccional opera contra la base de datos OLTP, garantizando los atributos de calidad QA-02, QA-03, QA-04 y QA-05. El agente CDC lee los logs de transacciones y publica los cambios en el Event Broker. Posteriormente, el procesador ETL valida y transforma los datos antes de escribirlos en el almacén columnar para su explotación analítica (QA-09, UC-05).

### Registro de decisión (ADR-002)

**Decisión:** Implementación de CDC basado en logs hacia un almacén columnar.

**Contexto:** Extraer métricas sin penalizar el sistema utilizado por los viajeros.

**Consecuencias positivas:**
- Garantiza el rendimiento analítico y el aislamiento de las consultas complejas.
- Reduce el consumo de recursos de la base de datos operativa al evitar consultas analíticas masivas sobre ella.

**Consecuencias negativas:**
- Requiere gestionar infraestructura adicional (Broker y agente CDC).
- Introduce consistencia eventual en los reportes, ya que los cambios pueden tardar segundos o minutos en reflejarse en el almacén analítico.

## Paso 7: Analizar el diseño y revisar el objetivo

Al utilizar un enfoque basado en logs, la base transaccional queda libre de bloqueos provocados por consultas de lectura analítica. Esto protege las métricas de latencia exigidas por el frontend (QA-02 y QA-03) y reserva la capacidad de cómputo para soportar la escalabilidad operativa (QA-05).

Paralelamente, el almacén columnar asegura que las métricas de tendencias se resuelvan con alto rendimiento (QA-09). El aislamiento estricto definido por CRN-02 se consolida mediante contratos claros (CON-03).

**Objetivo cumplido.**
