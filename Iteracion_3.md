# ADD Iteración 3: Diseño del Módulo de Soporte e Integración B2B con Agencias de Viajes

## Paso 1: Revisar entradas (review inputs)

### Propósito del diseño (Design purpose)
El propósito de esta tercera iteración es diseñar y refinar el subsistema de comunicación e integración con agencias de viajes externas, definiendo los mecanismos de interoperabilidad, resiliencia y seguridad necesarios para facilitar la resolución ágil de problemas e incidentes durante los viajes.

Se busca establecer las interfaces B2B, los contratos de API y las estrategias de tolerancia a fallas, como *Circuit Breaker* y reintentos controlados, de manera que los errores o las latencias de los servicios externos no comprometan la experiencia del usuario ni afecten la disponibilidad global de Trotamundos.

### Requerimientos funcionales primarios (Primary Functionality - UC)
*   **UC-04 (Resolución de problemas / Soporte agencias):** Integración con la agencia de viajes preferida del usuario para agilizar la resolución de consultas, inconvenientes e incidentes relacionados con sus reservas.

### Escenarios de atributos de calidad primarios (Quality attributes - QA)
*   **QA-02 (Performance - Refinamiento):** Absorber la sobrecarga de la validación de permisos y la traducción de formatos heterogéneos de proveedores para mantener el tiempo de respuesta de la plataforma web por debajo de los 800 ms.
*   **QA-04 (Disponibilidad - Refinamiento):** Aislar las fallas o caídas de las APIs externas de las agencias de viaje mediante *Circuit Breaker* para evitar que degraden la disponibilidad global del 99,99 % del sistema.
*   **QA-07 (Seguridad y privacidad):** Acceso autorizado a correos electrónicos y control estricto de permisos para compartir itinerarios únicamente con las personas designadas por el usuario.
*   **QA-08 (Modificabilidad / Extensibilidad):** La arquitectura deberá facilitar la incorporación de nuevos medios de transporte y proveedores externos, minimizando el impacto sobre los componentes existentes y evitando modificaciones significativas en el sistema.

### Restricciones (Constraints - CON)
*   **CON-02 (Interoperabilidad con APIs Heterogéneas de Terceros):** Condición ineludible al integrar la plataforma con las agencias de viajes preferidas (UC-04) y nuevos proveedores de transporte (QA-08). El sistema no posee control sobre los formatos, protocolos de comunicación ni tiempos de respuesta de estos sistemas externos.
*   **CON-03 (Enfoque Spec-Driven Development):** Obligatoriedad de definir contratos de API explícitos y estandarizados (OpenAPI / gRPC / Webhooks) para todas las interfaces de comunicación e integración B2B con terceros antes de su implementación.

### Preocupaciones Arquitectónicas (Architectural concerns - CRN)
*   **CRN-03 (Aislamiento de Dominios y Mapeo de Terceros):** Evitar que los modelos de datos propietarios o los cambios imprevistos en las APIs de las agencias de viaje y proveedores externos contaminen o alteren el modelo de dominio interno de "Trotamundos". (Se aborda mediante la Capa Anti-Corrupción - ACL).
*   **CRN-04 (Gobernanza de Identidad y Privacidad de Datos de Usuario):** Definir una estrategia segura para el manejo de credenciales/tokens de acceso (OAuth 2.0 / OpenID Connect) durante el escaneo de correos electrónicos y la autorización granular de itinerarios compartidos únicamente con personas designadas por el usuario (QA-07).

---

## Paso 2: Establecer objetivo de la iteración
Diseñar la arquitectura del módulo de integración B2B con agencias de viajes externas, contemplando la seguridad y privacidad de los datos de los usuarios y estableciendo mecanismos de extensión modular que faciliten la incorporación de nuevos proveedores de transporte.

Para ello, se definirán una **Capa Anti-Corrupción (ACL)** y adaptadores que desacoplan los modelos internos de Trotamundos de los contratos y estructuras de las agencias externas. Asimismo, se establecerán mecanismos de autorización granular (OAuth 2.0 / RBAC) para gestionar el acceso a correos electrónicos y el uso compartido de itinerarios, junto con tácticas de resiliencia, como *Circuit Breaker* y reintentos controlados, que permitan aislar las fallas de los servicios externos y preservar la estabilidad del sistema.

---

## Paso 3: Elegir elementos a refinar
Se seleccionan los elementos identificados conceptualmente en la primera iteración:
1.  La Capa Anti-Corrupción / Adaptadores de Integración (ACL).
2.  El Servicio de Autenticación y Autorización (OAuth 2.0 / Identidad).
3.  El Módulo de Comunicación y Resiliencia B2B.

---

## Paso 4: Elegir conceptos de diseño que satisfagan los Drivers

*   **Patrón Anti-Corruption Layer (ACL):** Se interpone entre las APIs externas heterogéneas y el núcleo de "Trotamundos". Traduce los modelos de datos propietarios de cada agencia de viajes o proveedor de transporte hacia un modelo de dominio canónico interno, aislando el sistema de cambios imprevistos en las interfaces de terceros.
*   **Patrón Adapter / Plugin:** Define contratos de interfaz uniformes (`IAgencyAdapter`, `ITransportProviderAdapter`) que permiten "enchufar" nuevas agencias y medios de transporte de forma modular sin alterar los componentes existentes.
    *   *Táctica de Modificabilidad:* Uso de intermediario (desacoplamiento estructural).
*   **Delegación de Autorización con OAuth 2.0 / OpenID Connect (OIDC):** Permite solicitar y gestionar tokens de acceso con alcance limitado (*scopes*) para la lectura autorizada de correos electrónicos sin almacenar credenciales ni contraseñas del usuario.
*   **Control de Acceso Granular (ABAC / RBAC):** Lógica de autorización que evalúa los atributos de la relación entre usuarios antes de permitir la visualización de un itinerario, garantizando que solo las personas explícitamente designadas puedan acceder.
    *   *Táctica de Seguridad:* Validar actores / Limitar acceso mediante verificación de firmas JWT y listas de control de acceso (ACLs de recursos).
*   **Patrón Circuit Breaker:** Monitorea el estado y la latencia de los endpoints B2B de las agencias externas. Si un proveedor falla o supera el tiempo de espera (*timeout*), abre el circuito e interrumpe las peticiones hacia ese destino, ejecutando una respuesta degradada grácil (*fallback*) para evitar el bloqueo de hilos.
*   **Integración Asíncrona vía Webhooks y Colas de Reintento (Exponential Backoff):** Las confirmaciones y cambios de estado desde las agencias se canalizan mediante recepción asíncrona de Webhooks, procesándose a través del Event Broker sin impactar la latencia web del usuario.
    *   *Táctica de Disponibilidad / Performance:* Manejo de excepciones / Respuesta degradada grácil e Invocación asíncrona.

---

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

*   **Módulo de Autorización y Delegación (API Gateway / AuthZ):** 
    Es el responsable de implementar el control de acceso. Utiliza OAuth 2.0 / OpenID Connect (OIDC) para solicitar y gestionar tokens con alcances limitados (*scopes*) que permiten la lectura autorizada de correos sin almacenar credenciales. Adicionalmente, implementa el Control de Acceso Granular (ABAC/RBAC) verificando las firmas JWT y evaluando los atributos de relación entre usuarios (mediante listas de control de acceso a recursos) antes de permitir la visualización de un itinerario compartido.

*   **Servicio de Integración y Adaptadores (Anti-Corruption Layer - ACL):** 
    Actúa como el intermediario estructural. Su responsabilidad es traducir los modelos de datos propietarios de agencias o proveedores hacia el modelo canónico interno de "Trotamundos". Expone y respeta contratos de interfaz uniformes (ej. `IAgencyAdapter`, `ITransportProviderAdapter`), operando bajo el patrón Adapter/Plugin para enchufar nuevos módulos sin alterar el *core*.

*   **Proxy de Resiliencia Externa (Circuit Breaker):** 
    Envoltura de red que intercepta todas las llamadas salientes. Su responsabilidad es monitorear el estado y latencia de los *endpoints* B2B de las agencias. Si detecta fallas o *timeouts*, abre el circuito, interrumpe las peticiones y ejecuta una respuesta degradada grácil (*fallback*).

*   **Gestor de Integración Asíncrona (Webhook Listener & Event Broker):** 
    Componente que expone *endpoints* para recibir actualizaciones externas. Canaliza las confirmaciones y cambios de estado desde las agencias mediante Webhooks, inyectándolos en el bus de eventos y utilizando colas de reintento con *Exponential Backoff* en caso de fallas transitorias de procesamiento.

![Iteracion_3](https://drive.google.com/uc?export=view&id=1UFrkjGIoLVYsFEcaQkwZWQrj2MpgM2e3)
## Paso 6: Esbozar vistas y registrar decisiones de diseño

Según el diagrama de diseño lógico plasmado, la arquitectura se estructura en cuatro capas horizontales conectadas mediante flujos síncronos directos y capturas en segundo plano: 

*   **Clientes y Acceso Seguro (01):** Las aplicaciones cliente (App móvil y Plataforma web) se comunican a través de HTTPS/WSS directamente con el nuevo "Módulo de Autorización y Delegación". Este componente unificado (API Gateway / AuthZ) asume la responsabilidad de la seguridad gestionando OIDC, los *scopes*, la verificación de firmas JWT y la evaluación de políticas ABAC/RBAC para proteger los itinerarios compartidos. 
*   **Gestión Operativa (02):** A través de una REST API/AuthZ, la petición segura llega al "Servicio de gestión de reservas", el cual ejecuta las operaciones CRUD (crear, consultar, modificar y eliminar itinerarios). Este servicio se conecta vía SQL a la "Base de datos transaccional" de naturaleza operacional (OLTP) para lecturas y escrituras. 
*   **Ingesta, Adaptadores y Resiliencia B2B (03):** Esta capa introduce tres nuevos componentes para interactuar con el exterior. El "Gestor Asíncrono" inyecta los webhooks recibidos en un bus utilizando colas *Exponential Backoff*. Luego, el "Servicio de Integración (ACL)" aplica un mapeo al modelo canónico de "Trotamundos" utilizando interfaces tipo `IAgencyAdapter` / *Plugin*. Finalmente, un "Proxy de Resiliencia" (*Circuit Breaker*) funciona como una envoltura de red B2B que ejecuta un *fallback* degradado grácil ante fallas en las "APIs de agencias" externas. 
*   **Pipeline de Analítica y Data Lake (04):** Un "Agente/conector CDC" ejecuta una captura de cambios en segundo plano (extracción no bloqueante) a partir del log de transacciones (WAL) de la BD transaccional. La información transita por "Servicios de anonimización" que filtran y enmascaran los datos PII, para luego aterrizar en un repositorio intermedio en la nube denominado "Data Lake (Raw Store)". Desde allí, los eventos crudos fluyen hacia un "Data Warehouse (OLAP)" columnar que soporta consultas multidimensionales, las cuales son expuestas finalmente a través de una "API de Analítica y Reportes". 

### Registro de Decisión (ADR-004): Incorporación de Resiliencia B2B, Extensibilidad y Seguridad Granular 

*   **Contexto:** Se requiere aislar fallas de las agencias externas, permitir la conexión de nuevos proveedores sin impacto estructural y controlar granularmente quién accede a un viaje compartido. 
*   **Decisión:** Implementar un Módulo de Autorización y Delegación (OIDC + ABAC/RBAC) en la capa de acceso, un Gestor Asíncrono, una ACL basada en interfaces *Plugin* y un Proxy de Resiliencia (*Circuit Breaker*) frente a los proveedores B2B. 
*   **Consecuencias Positivas:** La capa operativa y la UI quedan totalmente protegidas frente a bloqueos o caídas de APIs de agencias; los accesos son controlados de forma centralizada sin sobrecargar la lógica de negocio; se facilita la adición modular de nuevos transportes. 
*   **Consecuencias Negativas:** Aumenta la complejidad del enrutamiento de la red interna y la carga operativa por mantener infraestructura extra como el Data Lake intermedio y el Gestor Asíncrono. 


## Paso 7: Analizar el diseño y revisar el objetivo

Al interponer una Capa Anti-Corrupción (ACL) con adaptadores modulares, el modelo de dominio interno queda completamente aislado de las APIs heterogéneas de terceros (**CRN-03**, **CON-02**), permitiendo la incorporación ágil de nuevos proveedores e integraciones con agencias (**QA-08**, **UC-04**). 

Paralelamente, la delegación con OAuth 2.0 y el control de acceso granular (RBAC/ABAC) garantizan el acceso estricto a correos e itinerarios compartidos (**QA-07**, **CRN-04**). La sobrecarga de traducción se absorbe con caché en memoria para preservar la latencia del frontend (**QA-02**), mientras que el patrón *Circuit Breaker* y los Webhooks asíncronos evitan que las caídas externas afecten la disponibilidad global (**QA-04**), todo respaldado por contratos claros (**CON-03**). **Objetivo cumplido.**

```eof
