# ADD — Iteración 3: Diseño del módulo de soporte e integración B2B con agencias de viajes

> **Estado:** Diseño arquitectónico definido; validaciones de integración, seguridad, resiliencia y rendimiento pendientes.  
> **Referencia principal:** Informe «TPE diseño de sistemas», Iteración 3.  
> **Última actualización documental:** 2026-11-22.

## Paso 1: Revisar entradas (*Review Inputs*)

### Propósito del diseño (*Design Purpose*)

Refinar el subsistema de comunicación e integración con agencias de viajes externas de Trotamundos, definiendo los mecanismos de interoperabilidad, resiliencia y seguridad necesarios para facilitar la resolución de incidentes de los viajeros. Se busca impedir que los cambios de formatos, errores o latencias de los proveedores comprometan el modelo interno, la respuesta del panel o la disponibilidad de los servicios.

### Requerimientos funcionales primarios (UC)

- **UC-04 — Resolución de problemas / soporte con agencias:** integración con la agencia de viajes preferida del usuario para facilitar consultas, inconvenientes e incidentes relativos a sus reservas.

### Escenarios de atributos de calidad (QA)

- **QA-02 — Rendimiento web:** orientar el diseño a mantener las operaciones habituales del panel por debajo de **800 ms**, aun considerando autorizaciones y traducciones de datos.
- **QA-04 — Disponibilidad:** aislar las fallas y demoras de las APIs externas con mecanismos de resiliencia, buscando la disponibilidad mensual objetivo del **99,99 %**.
- **QA-07 — Seguridad y autorización:** acceder de forma autorizada a los proveedores externos y asegurar que solo las personas designadas puedan ver itinerarios compartidos.
- **QA-08 — Modificabilidad y extensibilidad:** incorporar nuevos proveedores y medios de transporte minimizando modificaciones en los servicios principales.

### Restricciones (CON)

- **CON-02 — APIs heterogéneas de terceros:** los proveedores y agencias tienen esquemas, protocolos, tiempos de respuesta y políticas que Trotamundos no controla.
- **CON-03 — Spec-Driven Development:** definir contratos explícitos y estandarizados para interfaces B2B (por ejemplo, OpenAPI, gRPC o webhooks) antes de su implementación.

### Preocupaciones arquitectónicas (CRN)

- **CRN-03 — Aislamiento de dominios y mapeo de terceros:** evitar que los modelos propietarios y cambios de las APIs externas se propaguen al dominio interno mediante una **Anti-Corruption Layer (ACL)**.
- **CRN-04 — Identidad y privacidad:** gestionar tokens y permisos delegados (OAuth 2.0 / OpenID Connect cuando corresponda) y autorización granular de itinerarios compartidos.

## Paso 2: Establecer el objetivo de la iteración

Diseñar la integración B2B con agencias de viajes externas para el caso **UC-04**, protegiendo el dominio de Trotamundos frente a cambios de contratos y fallas de servicios de terceros. Se definen una **ACL con adaptadores**, un **módulo de autorización y delegación** y un **proxy de resiliencia** que combina Circuit Breaker, timeouts y reintentos controlados. El diseño también contempla la recepción de webhooks y su procesamiento asíncrono a través del broker establecido en la Iteración 1.

Estas decisiones procuran mejorar la interoperabilidad (**CON-02**), la modificabilidad (**QA-08**), el control de acceso (**QA-07**) y la disponibilidad y el rendimiento (**QA-04**, **QA-02**). Su efectividad debe verificarse con pruebas.

## Paso 3: Elegir los elementos a refinar

Se refinan elementos previstos en la arquitectura macro de la Iteración 1:

1. **Capa Anti-Corruption / Adaptadores de Integración (ACL):** traduce formatos externos al modelo canónico de Trotamundos.
2. **Servicio de Autenticación y Autorización / API Gateway:** controla el acceso de clientes y las autorizaciones relacionadas con recursos y proveedores.
3. **Módulo de Comunicación y Resiliencia B2B:** encapsula la comunicación con agencias, el manejo de fallas y la recepción de actualizaciones asíncronas.

El pipeline de datos analíticos introducido conceptualmente en la Iteración 1 y refinado en la Iteración 2 permanece como parte del contexto de la arquitectura; no es el objetivo principal de esta iteración.

## Paso 4: Evaluar y seleccionar alternativas arquitectónicas

Se consideran distintas estrategias para cumplir con los drivers de la integración B2B:

| Aspecto | Alternativa más directa | Alternativa seleccionada y motivo |
|---|---|---|
| Integración con proveedores | Incorporar traducciones y modelos externos dentro de los servicios de negocio. | **ACL + adaptadores/Plugin:** aísla formatos heterogéneos y reduce el impacto de incorporar o modificar proveedores (**QA-08**, **CON-02**, **CRN-03**). |
| Autorización de acceso | Controles dispersos o basados únicamente en roles generales. | **Módulo de autorización y delegación con OAuth 2.0/OIDC y políticas ABAC/RBAC:** permite evaluar los permisos asociados a usuarios y recursos (**QA-07**, **CRN-04**). |
| Errores de APIs externas | Llamadas directas o solo reintentos sin aislamiento de fallas persistentes. | **Circuit Breaker + timeouts + reintentos controlados:** limita la propagación de fallas y permite respuestas degradadas cuando corresponda (**QA-04**, **QA-02**). |
| Recepción de actualizaciones | Procesamiento completo dentro de cada solicitud webhook. | **Webhook Listener + RabbitMQ:** permite validar y desacoplar la recepción del procesamiento mediante mensajería asíncrona. |

Estas tácticas no demuestran por sí solas el cumplimiento de las métricas. La elección de **RabbitMQ**, frente a Kafka, ya se encuentra registrada en el **ADR-003**; no se vuelve a decidir el broker en esta iteración.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

- **Módulo de Autorización y Delegación (API Gateway / AuthZ):** centraliza el acceso, valida credenciales y tokens, y aplica políticas de autorización. **OAuth 2.0** permite gestionar permisos delegados mediante *scopes* sin almacenar contraseñas de los proveedores; **OIDC** complementa la autenticación cuando corresponde. Las políticas **ABAC/RBAC** evalúan roles, atributos, propiedad y relación con el itinerario para impedir accesos no autorizados (**QA-07**).
- **Servicio de Integración y Adaptadores (ACL):** transforma estructuras propias de agencias y proveedores al **modelo canónico de Trotamundos**. Define interfaces uniformes, tales como `IAgencyAdapter` e `ITransportProviderAdapter`, y utiliza el patrón **Adapter/Plugin** para agregar integraciones con menor impacto sobre el dominio interno (**QA-08**, **CRN-03**).
- **Proxy de Resiliencia Externa (Circuit Breaker):** envuelve las llamadas salientes a APIs de agencias y proveedores. Emplea **timeouts**, seguimiento de errores y estados **Closed**, **Open** y **Half-Open**; contempla **Exponential Backoff** para fallas transitorias, operaciones seguras de repetir y respuestas degradadas (*fallback*) cuando sean viables (**QA-02**, **QA-04**).
- **Gestor de Integración Asíncrona (Webhook Listener & Event Broker):** recibe y valida webhooks externos, publica eventos en **RabbitMQ** y permite que consumidores los procesen desacoplados del origen. Se prevén **deduplicación**, **idempotencia**, reintentos controlados y una **Dead Letter Queue (DLQ)** para mensajes que no pudieron procesarse.
- **Servicio de Gestión de Reservas y Base OLTP:** continúan gestionando las operaciones CRUD y los datos transaccionales; utilizan contratos internos sin depender directamente de los esquemas de proveedores.
- **Pipeline de Analítica (CDC / anonimización / OLAP):** se conserva como subsistema previamente refinado; recibe cambios de OLTP para explotación analítica y no reemplaza las responsabilidades de los servicios operativos.

Las interfaces externas deberán quedar descritas mediante contratos explícitos y versionados conforme a **CON-03**. Las responsabilidades anteriores describen el **diseño propuesto**, no una implementación ya verificada.

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Vista de Componentes y Conectores (C&C)

El diseño lógico se organiza en cuatro niveles:

1. **Clientes y acceso seguro:** App Móvil y Plataforma Web se comunican por HTTPS/WSS con el módulo API Gateway/AuthZ, que verifica identidad y permisos antes de acceder a los recursos.
2. **Gestión operativa:** el Servicio de Gestión de Reservas atiende operaciones CRUD y se comunica con la base **OLTP**.
3. **Ingesta, adaptadores y resiliencia B2B:** el Gestor Asíncrono recibe webhooks, valida y publica eventos en **RabbitMQ**; los consumidores procesan los eventos y emplean una **ACL** para traducir al modelo canónico. El **Proxy de Resiliencia** protege las llamadas salientes hacia agencias mediante Circuit Breaker y mecanismos de recuperación.
4. **Analítica:** se mantiene el flujo conceptual **OLTP → CDC → anonimización/transformación → Data Lake / OLAP → API de Analítica**, refinado en la Iteración 2.

![Diagrama de componentes y conectores — Iteración 3](https://drive.google.com/uc?export=view&id=1bRX_NQvaY1w3QOg2zPxV02Wf2rfHP0xH)

[Ver diagrama original en Google Drive](https://drive.google.com/file/d/1bRX_NQvaY1w3QOg2zPxV02Wf2rfHP0xH/view?usp=drive_link)

> **Nota:** el formato `uc?export=view` puede no mostrarse dentro de GitHub Wiki debido a las restricciones de Google Drive. En ese caso, se recomienda alojar el PNG directamente en GitHub. El enlace de arriba permite abrir el archivo aunque no se renderice embebido.

### Decisiones registradas

- **[ADR-005 — Integración con agencias mediante ACL y adaptadores](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-005-acl-adaptadores.md):** protege el dominio interno y facilita incorporar proveedores mediante interfaces comunes.
- **[ADR-006 — Resiliencia mediante Circuit Breaker](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-006-circuit-breaker.md):** define Circuit Breaker, timeouts y reintentos controlados.
- **[ADR-003 — Comunicación asíncrona con RabbitMQ](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-003-event-broker.md):** decisión previa reutilizada para recepción y procesamiento de eventos.

La autorización granular mediante OIDC y ABAC/RBAC aparece en el diseño del informe; **por el momento no cuenta con un ADR independiente**.

### Consecuencias principales

**Positivas:** reducción del acoplamiento con proveedores, aislamiento de fallas, protección del acceso a itinerarios compartidos y posibilidad de procesar actualizaciones sin bloquear el flujo interactivo.

**Negativas:** mayor complejidad de mantenimiento de adaptadores y políticas de autorización; nuevos componentes de infraestructura; posibilidad de respuestas degradadas y consistencia eventual de los eventos externos.

## Paso 7: Analizar el diseño y revisar el objetivo

### Verificación contra drivers, métricas y restricciones

| Driver o preocupación | Estado en la iteración | Verificación pendiente |
|---|---|---|
| **QA-08 / CON-02 / CON-03 / CRN-03** — Modificabilidad e interoperabilidad | Resueltos **a nivel de diseño** mediante ACL, modelo canónico, adaptadores y contratos. | Introducir o modificar un proveedor y comprobar que los cambios no se propaguen a la lógica central; validar contratos. |
| **QA-07 / CRN-04** — Seguridad y autorización | Abordados arquitectónicamente mediante OAuth 2.0/OIDC y ABAC/RBAC. | Pruebas de autorización que demuestren que solo usuarios habilitados acceden a cada itinerario. |
| **QA-01** — Actualizaciones de reservas en menos de cinco minutos desde la notificación del proveedor | Abordado mediante webhooks, RabbitMQ y procesamiento asíncrono. | Medir demoras de recepción, cola, reintentos y actualización. |
| **QA-02** — Respuesta web inferior a 800 ms | Abordado mediante desacoplamiento y control de esperas en integraciones externas. | Medir latencia extremo a extremo con proveedores lentos o fallidos. |
| **QA-04** — Disponibilidad mensual objetivo del 99,99 % | Abordado mediante Circuit Breaker, timeouts y fallback. | Realizar pruebas de fallas controladas y medir continuidad/recuperación. |

### Riesgos residuales y *trade-offs*

- **Degradación funcional ante caídas de terceros (QA-04):** el sistema puede mantener partes del panel accesibles, pero mostrar información previamente sincronizada y advertir que no está actualizada.
- **Consistencia eventual y duplicación de mensajes (QA-01 / QA-04):** los webhooks y reintentos pueden entregar eventos repetidos; por eso son necesarios consumidores idempotentes, deduplicación y DLQ.
- **Complejidad de autorización (QA-07):** las reglas ABAC/RBAC requieren gobernanza y pruebas; el acceso a correo y proveedores también depende de sistemas externos de identidad.
- **Mantenimiento de adaptadores (CON-02 / CRN-03):** cambiar contratos de terceros obliga a actualizar transformaciones específicas, aunque se evita propagar esos cambios al modelo central.

### Resultado de la iteración

**Objetivo alcanzado a nivel de diseño:** se definieron las responsabilidades y patrones de comunicación del subsistema B2B, sus puntos de control de acceso y sus tácticas de resiliencia. **No se considera demostrado** el cumplimiento de QA-01, QA-02, QA-04, QA-07 o QA-08 hasta realizar las pruebas de integración, seguridad, rendimiento y fallas correspondientes.

**Pendientes para validar en el prototipo:** contratos concretos de APIs/webhooks, manejo de duplicados y DLQ, políticas de acceso por recurso y escenarios de proveedores caídos o lentos.
