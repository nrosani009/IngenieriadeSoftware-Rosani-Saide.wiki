# ADD — Iteración 5: Diseño del Asistente Virtual y Escalamiento a Agencias de Viajes

> **Alcance:** incorporación del módulo avanzado obligatorio (UC-06, Opción B: Asistente Virtual) y refinamiento del soporte B2B definido en la Iteración 3. La arquitectura descrita es una **propuesta de diseño**; la implementación y las pruebas se distinguen expresamente de sus objetivos.

## Paso 1: Revisar entradas (Review Inputs)

### Propósito del diseño (Design Purpose)

Esta quinta iteración refina el subsistema de soporte definido en la Iteración 3 para incorporar un **asistente virtual como primer nivel de atención**. El objetivo es atender consultas sencillas sobre reservas y **derivar los casos complejos a la agencia de viajes preferida**, sin duplicar la arquitectura de integración B2B ya diseñada ni introducir complejidad innecesaria en el prototipo académico.

### Requerimientos funcionales primarios (UC)

- **UC-06 — Módulo avanzado, Opción B (Asistente Virtual):** atención conversacional de primer nivel para consultas de estado, incidencias menores y solicitudes de reprogramación, con derivación de casos complejos a la agencia preferida. Se selecciona esta opción en lugar del sistema de recomendaciones (Opción A).
- **UC-04 — Soporte con agencias:** integración de la gestión de consultas y el escalamiento hacia la agencia preferida, refinando el flujo B2B de la Iteración 3.
- **UC-02 — Gestión manual de reservas (apoyo):** consulta de datos actualizados de reservas del usuario para brindar respuestas contextualizadas, **sin modificar** las operaciones CRUD existentes.

### Escenarios de atributos de calidad primarios (QA)

- **QA-07 — Seguridad y privacidad:** permitir consultar únicamente las reservas del usuario autenticado, impedir la exposición de itinerarios ajenos y minimizar los datos enviados a terceros.
- **QA-08 — Modificabilidad y extensibilidad:** incorporar intenciones de consulta y reglas de derivación sin alterar el núcleo de gestión de reservas ni los adaptadores de agencias.
- **QA-02 — Latencia web (refinamiento):** evitar llamadas síncronas a agencias externas para responder consultas sencillas. El objetivo global de respuesta inferior a **800 ms** continúa pendiente de medición.
- **QA-04 — Disponibilidad (refinamiento):** brindar una respuesta local o un estado de derivación ante la indisponibilidad de la agencia, sin afirmar que el prototipo cumple por sí mismo el **99,99 %** de disponibilidad global.

### Restricciones (CON)

- **CON-02 — APIs heterogéneas de terceros:** toda derivación hacia agencias queda detrás de la interfaz de integración B2B previamente definida; no se controlan los contratos ni la disponibilidad de las APIs externas.
- **CON-03 — Spec-driven Development:** especificar entradas, salidas, errores y reglas de autorización mediante contratos verificables antes de implementar o ampliar operaciones.

### Preocupaciones arquitectónicas (CRN)

- **CRN-03 — Aislamiento de dominios:** separar la clasificación y la derivación de consultas de los formatos propios de las agencias, reutilizando conceptualmente la **Anti-Corruption Layer (ACL)** de la Iteración 3.
- **CRN-04 — Identidad y privacidad:** verificar la propiedad de las reservas y evitar transferir datos personales innecesarios durante el escalamiento.

## Paso 2: Establecer objetivo de la iteración

Diseñar un asistente virtual como punto de entrada a las consultas de soporte. Debe identificar intenciones sencillas, consultar información autorizada de reservas y responder al usuario; cuando el caso exceda el primer nivel, debe **clasificarlo y solicitar su derivación** a la agencia preferida. Se reutiliza el subsistema B2B de la Iteración 3 y se busca validar los contratos en un prototipo local ejecutable.

**Criterio de alcance del prototipo:** demostrar una consulta contextual sobre el estado de una reserva y una **derivación simulada** de un caso complejo, con pruebas automatizadas. No se exige un modelo de IA generativa ni reprogramaciones reales en los sistemas de proveedores.

## Paso 3: Elegir elementos a refinar

Se refinan componentes ya presentes en el diseño:

1. **Módulo de Soporte / Gestión de Incidentes (UC-04)**, como responsable del seguimiento de casos.
2. **Servicio de Gestión de Reservas**, como fuente autorizada para consultas de estado.
3. **ACL y adaptadores de agencias** definidos en la Iteración 3, como frontera de la integración B2B.

Se incorpora un componente lógico de **Asistente Virtual / Clasificador de Consultas** y se delimita el **contrato de derivación**. Este refinamiento es funcional y contractual: **no cambia** la topología global, el Event Broker ni la infraestructura multirregión previamente propuesta.

## Paso 4: Evaluación y selección de alternativas arquitectónicas

| Alternativa | Ventajas | Limitaciones |
|---|---|---|
| **A. Modelo de lenguaje externo** | Mayor flexibilidad para interpretar consultas | Dependencia de terceros, costos y controles adicionales de privacidad |
| **B. Motor conversacional completo** | Gestión avanzada de sesiones y flujos | Mayor complejidad para el alcance académico |
| **C. Asistente determinista por reglas e intenciones** | Implementación acotada, comportamiento reproducible y pruebas verificables | Menor cobertura de lenguaje natural y mantenimiento manual de reglas |

**Decisión seleccionada: alternativa C.** El asistente se basa en reglas e intenciones explícitas, con consulta controlada al dominio de reservas y derivación de casos complejos. Los contratos se mantienen estables para permitir una sustitución futura del clasificador sin alterar las responsabilidades de reservas o agencias.

**Tácticas arquitectónicas aplicadas:**

- **Seguridad:** verificar la propiedad de la reserva antes de consultar sus datos.
- **Modificabilidad:** separar clasificación, consulta de dominio y derivación.
- **Disponibilidad:** respuestas locales y degradación explícita cuando la derivación externa no esté disponible.
- **Rendimiento:** evitar invocaciones externas en las consultas simples.

Estas tácticas **no acreditan automáticamente** el cumplimiento de las métricas globales; se requiere validación.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

| Componente | Responsabilidad |
|---|---|
| **Interfaz de Soporte (Web / App móvil)** | Captura el mensaje y los parámetros mínimos de la consulta; presenta la respuesta o el estado de derivación sin acceder directamente a la base de datos. |
| **Asistente Virtual / Clasificador** | Reconoce intenciones conocidas con reglas explícitas y decide entre respuesta local, solicitud de datos adicionales o escalamiento. No modifica reservas de forma autónoma. |
| **Servicio de Gestión de Reservas** | Consulta el estado de reservas mediante su interfaz de dominio y valida que pertenezcan al usuario autenticado. |
| **Gestor de Casos de Soporte** | Registra la solicitud, su clasificación y su estado, conservando solo los datos necesarios para trazabilidad. |
| **Interfaz de Derivación / Adaptador de Agencia (ACL)** | Recibe casos complejos y los traduce al contrato B2B. En el prototipo puede confirmar explícitamente una **simulación**; en la arquitectura objetivo aplica la resiliencia prevista en la Iteración 3. |

### Contratos propuestos

- **`POST /support`**: recibe un mensaje y, opcionalmente, una referencia de reserva.
- La respuesta estructurada informa **tipo de atención, mensaje, identificador de caso y estado de derivación**.
- La consulta de reservas debe reutilizar interfaces existentes cuando sea posible.
- Deben distinguirse una respuesta resuelta localmente, un escalamiento real y un **escalamiento simulado**.
- Se deben especificar errores para datos inválidos, recursos ajenos e intenciones no reconocidas.

Los contratos aquí descritos son los **propuestos en el informe**; su existencia y cumplimiento en el código deben verificarse por separado.

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Vista de Componentes y Conectores (C&C)

La vista lógica describe los siguientes recorridos:

- **Camino común:** Cliente web o móvil → API de Soporte / Autorización → Asistente Virtual / Clasificador.
- **Consulta sencilla:** Asistente → Servicio de Gestión de Reservas → base **OLTP** → respuesta al usuario.
- **Caso complejo:** Asistente → Gestor de Casos → Interfaz de Derivación (**ACL**) → agencia externa. El registro de casos conserva el estado de atención.

La comunicación con agencias reutiliza los mecanismos de integración y resiliencia de la Iteración 3.

![Vista de Componentes y Conectores — Iteración 5](https://drive.google.com/uc?export=view&id=1ZIOfxLO0Nt5yy1cNBfWCGHcJXPSZJ66L)

[Ver diagrama de la Iteración 5 en Google Drive](https://drive.google.com/file/d/1ZIOfxLO0Nt5yy1cNBfWCGHcJXPSZJ66L/view)

### Flujo A — Consulta sencilla

1. El usuario autenticado envía un mensaje y, si corresponde, el identificador de una reserva.
2. El clasificador reconoce la intención.
3. El servicio valida la propiedad de la reserva.
4. Obtiene el estado y produce una respuesta concreta.
5. Registra el resultado cuando corresponda, **sin llamar a una agencia externa**.

### Flujo B — Caso complejo

1. El usuario presenta una consulta que el primer nivel no puede resolver.
2. El clasificador la marca para derivación.
3. El gestor registra el caso.
4. El adaptador prepara la solicitud para la agencia preferida.
5. El sistema informa el estado y diferencia explícitamente **envío real** de **simulación**.

### Vista del prototipo y alcance de la implementación

El informe describe un prototipo local basado en **FastAPI**, módulos **Python**, **SQLite** operacional y un endpoint de soporte, que representa parcialmente los flujos anteriores. La consulta contextual de reservas y las pruebas deben comprobarse en el código definitivo. Este alcance **no demuestra** integración B2B real, un modelo generativo ni despliegue productivo.

### Registro de decisiones arquitectónicas

- **ADR-009 — Asistente virtual determinista de primer nivel y derivación a agencias:** el informe lo registra como decisión aceptada para la arquitectura objetivo.
- **ADR-005 — ACL y adaptadores:** se reutiliza para mantener separados los contratos de agencias y el dominio interno.
- **ADR-006 — Circuit Breaker y resiliencia B2B:** mantiene la protección de las comunicaciones externas de la arquitectura objetivo.

**Decisión:** diseñar un asistente por reglas con consulta autorizada de reservas y derivación contractual al módulo B2B existente; simular localmente la integración con agencias para la demostración.

**Consecuencias positivas:** implementación reducida y reproducible, pruebas deterministas, menor exposición de datos a terceros y trazabilidad entre UC-06, UC-04, contratos y código.

**Consecuencias negativas:** cobertura limitada de lenguaje natural, mantenimiento manual de reglas y ausencia de resolución automática de casos complejos o reprogramaciones reales.

## Paso 7: Analizar el diseño y revisar el objetivo

### Verificación contra drivers, métricas y restricciones

| Driver / restricción | Estado en el informe | Evidencia o validación pendiente |
|---|---|---|
| **UC-06 y UC-04** | Abordados en diseño | Demostrar una consulta contextual y el registro de una derivación simulada; no se afirma reprogramación real. |
| **QA-07 y CRN-04** | Abordados arquitectónicamente | Probar la autorización por propietario, incluido el intento de consultar la reserva de otro usuario; credenciales de demostración no equivalen a OAuth2/OIDC productivo. |
| **QA-08, CON-02, CON-03 y CRN-03** | Resueltos conceptualmente en diseño | Vincular intención, endpoint, respuesta, adaptador y prueba; verificar la integración. |
| **QA-02 y QA-04** | Abordados mediante respuesta local y degradación | Medir latencia y disponibilidad; el prototipo local no prueba menos de 800 ms ni 99,99 % global. |

### Riesgos residuales y trade-offs

- **Intenciones limitadas:** las reglas pueden interpretar mal mensajes ambiguos; se contempla pedir aclaración o derivar, sin prometer comprensión conversacional general.
- **Escalamiento simulado:** el registro del caso no garantiza recepción ni resolución por parte de una agencia. Debe informarse expresamente.
- **Privacidad de viajes:** la referencia a una reserva exige control de propiedad y minimización de datos; se requieren pruebas de autorización.
- **Evolución del asistente:** nuevas intenciones requieren ampliar reglas y pruebas. Los contratos estables permiten mejorar el clasificador más adelante.

### Resultado de la iteración

La quinta iteración incorpora al diseño el módulo avanzado **Opción B — Asistente Virtual**, lo conecta con UC-04 y define su relación con el soporte B2B y los contratos del prototipo. Los elementos implementados, simulados y aún pendientes de comprobación deben mantenerse diferenciados al presentar la entrega.

---

**Fuente principal:** informe *TPE diseño sis. software — Nicolás Rosani y Felipe Saide*, pestaña **ADD Iteración 5: Asistente Virtual y Soporte**.

**Referencias del proyecto:** [Repositorio Trotamundos](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide) · [ADR-005](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-005-acl-adaptadores.md) · [ADR-006](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-006-circuit-breaker.md)

*Nota editorial: la existencia de ADR-009 en el repositorio y la verificación del prototipo se deben comprobar antes de afirmar que fueron publicados o validados.*
