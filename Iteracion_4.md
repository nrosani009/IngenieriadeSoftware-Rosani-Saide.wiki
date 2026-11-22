# ADD — Iteración 4: Optimización del rendimiento móvil y distribución global

> **Estado:** Diseño arquitectónico definido; cumplimiento de métricas pendiente de validación.  
> **Alcance:** Refinamiento del acceso móvil y de la topología externa de distribución, sin presentar la infraestructura como implementada.

## Paso 1: Revisar entradas (Review inputs)

### Propósito del diseño (Design purpose)

Establecer la estructura táctica y los patrones de acceso a datos en el cliente móvil para optimizar el rendimiento percibido y la eficiencia del renderizado inicial. Se busca abordar un **First Contentful Paint (FCP) inferior a 1,4 segundos** y un tiempo de respuesta web **inferior a 800 ms**, mediante distribución geográfica, reducción de datos transferidos y carga progresiva. Estas cifras son **objetivos de calidad**, no resultados comprobados.

### Requerimientos funcionales primarios (UC)

- **Visualización del panel de viajes desde la aplicación móvil:** refinamiento de **UC-02 (gestión manual de reservas)** y **UC-03 (agrupación y ciclo de vida de viajes)**. No se define un caso de uso independiente ni se cambia el significado original de UC-03.

### Escenarios de atributos de calidad (QA)

- **QA-02 — Rendimiento web:** tiempo de respuesta inferior a **800 ms** en operaciones habituales.
- **QA-03 — Rendimiento móvil:** **FCP inferior a 1,4 segundos**.
- **QA-10 — Distribución global:** reducir la latencia geográfica mediante distribución regional de servicios y recursos.

**Nota de trazabilidad:** QA-08 corresponde a **modificabilidad y extensibilidad**, no a distribución global; por ello, el driver de esta iteración es QA-10.

### Restricciones (CON)

- **CON-01 — Infraestructura SaaS/Cloud:** el diseño debe contemplar despliegue en nube pública con capacidad de operación internacional.

### Preocupaciones arquitectónicas (CRN)

- Refinar la entrega de contenido estático y solicitudes dinámicas a usuarios distribuidos geográficamente.
- Adaptar las respuestas al cliente móvil sin trasladar al frontend la composición de datos de múltiples microservicios.
- Mantener claras las responsabilidades entre **Global Load Balancer (GLB)**, **API Gateway** y **Mobile Backend for Frontend (BFF)**.

## Paso 2: Establecer objetivo de la iteración

Diseñar la topología de red externa y refinar la entrega de datos (*payloads*) desde el API Gateway hacia la aplicación móvil. Se busca disminuir el impacto de la distancia geográfica y del volumen de información transferida mediante una **CDN con Edge Caching**, un **Global Load Balancer**, un **Mobile BFF** y **Lazy Loading**. El objetivo es favorecer el rendimiento inicial de la interfaz, sujeto a mediciones posteriores en condiciones de uso representativas.

## Paso 3: Elegir elementos a refinar

Se seleccionan los siguientes elementos de la arquitectura establecida en iteraciones anteriores:

- **Aplicación móvil (Frontend):** priorización del contenido inicial y carga progresiva del itinerario.
- **API Gateway / módulo de acceso y autorización:** enrutamiento de solicitudes hacia los servicios internos correspondientes.
- **Servicios de reservas:** provisión de datos para construir las respuestas del panel móvil.

Se incorpora y refina una **topología de distribución externa** formada por CDN y GLB, y se introduce un **Mobile BFF** como componente específico de adaptación de respuestas móviles. El API Gateway y el BFF mantienen responsabilidades diferenciadas.

## Paso 4: Evaluación y selección de alternativas arquitectónicas

Se evaluaron alternativas para abordar dos problemas complementarios: la **distribución geográfica de solicitudes y recursos** y la **cantidad de información que debe recuperar el cliente móvil**.

### Distribución global (ADR-007)

| Alternativa | Ventajas | Desventajas |
| --- | --- | --- |
| Región única | Menor complejidad y costo inicial. | Mayor latencia potencial para usuarios alejados y dependencia de una sola región. |
| Despliegue multirregión sin distribución perimetral | Acerca servicios a distintas zonas geográficas. | Requiere coordinación regional y no proporciona por sí mismo caché perimetral. |
| **CDN + GLB con despliegue multirregión (seleccionada)** | CDN para recursos estáticos y enrutamiento dinámico a regiones adecuadas y saludables. | Mayor complejidad, costos, invalidación de caché y coordinación de datos entre regiones. |

### Adaptación de respuestas móviles (ADR-008)

| Alternativa | Ventajas | Desventajas |
| --- | --- | --- |
| Consumo directo de microservicios | Menos componentes intermedios. | Acoplamiento del cliente con servicios internos y potencial multiplicación de solicitudes. |
| API Gateway con respuestas generales | Reutiliza el punto de entrada existente. | Puede enviar atributos innecesarios y requerir varias consultas por pantalla. |
| **Mobile BFF (seleccionada)** | Consolida información y aplica *Data Trimming* según las necesidades móviles. | Introduce una capa y contratos adicionales que requieren mantenimiento. |

Las alternativas seleccionadas combinan **CDN + GLB** para abordar distribución y latencia geográfica, con **Mobile BFF + Lazy Loading** para reducir el volumen de datos inicial y favorecer una visualización progresiva. Su eficacia requiere validación.

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

- **App Móvil (Frontend):** renderiza inicialmente la información prioritaria de las reservas correspondientes a los **próximos tres días de viaje**; el resto se consulta bajo demanda mediante **Lazy Loading**. Está orientada a **QA-03**.
- **Mobile BFF:** recupera y consolida datos de los servicios internos y aplica **Data Trimming** para devolver únicamente los campos necesarios para las pantallas móviles. Busca reducir el tamaño de las respuestas y la cantidad de solicitudes realizadas desde el dispositivo (**QA-02, QA-03**).
- **CDN / Edge Caching:** distribuye recursos estáticos (imágenes, íconos y archivos de la interfaz) desde nodos perimetrales próximos a los usuarios (**QA-03, QA-10**).
- **Global Load Balancer (GLB):** dirige solicitudes dinámicas a regiones disponibles considerando proximidad geográfica, estado de salud y capacidad, y contempla conmutación hacia otra región ante fallas (**QA-02, QA-10**).
- **API Gateway:** centraliza el punto de entrada, el acceso autorizado y el enrutamiento a los servicios internos; para el tráfico móvil deriva la solicitud al **Mobile BFF** de la región seleccionada (**QA-02, QA-10**).

La selección de región puede basarse en la ubicación aproximada por IP y en verificaciones de disponibilidad; **no requiere utilizar GPS** del dispositivo. Los contratos específicos del BFF deben quedar definidos y validados conforme al enfoque *Spec-Driven Development* adoptado en el proyecto.

## Paso 6: Esbozar vistas y registrar decisiones de diseño

### Vista de componentes y conectores (C&C)

La vista lógica identifica el flujo principal de acceso móvil: la **CDN** sirve recursos estáticos; el **GLB** distribuye las solicitudes dinámicas; el **API Gateway** aplica las políticas de acceso y enrutamiento; el **Mobile BFF** consolida solicitudes y devuelve datos reducidos desde los servicios internos. La aplicación móvil construye inicialmente la vista de los próximos tres días y recupera los datos restantes cuando se necesitan.

![Iteración 4 — Vista de componentes y conectores](https://drive.google.com/uc?export=view&id=1opCDqm7ANpNBW59nuyxyq0MSczH2dLfU)

[Ver la vista de componentes y conectores en Google Drive](https://drive.google.com/file/d/1opCDqm7ANpNBW59nuyxyq0MSczH2dLfU/view)

### Vista de despliegue

La vista propuesta representa la distribución de Trotamundos sobre **AWS Cloud multirregión**, con dos regiones que alojan **API Gateway, Mobile BFF, microservicios de reservas y bases de datos OLTP**. Las aplicaciones web y móvil obtienen recursos estáticos desde una CDN global con *Edge Caching*, mientras las solicitudes HTTPS dinámicas pasan por un **GLB**, que selecciona una región según proximidad, salud y capacidad, con posibilidad de *failover* regional.

Dentro de cada región, el **API Gateway** dirige el tráfico móvil hacia el **Mobile BFF** y el tráfico web hacia los servicios correspondientes sin pasar por ese BFF. La aplicación móvil prioriza los próximos tres días del itinerario y realiza **Lazy Loading** para contenido posterior. Esta es una **propuesta arquitectónica compatible con CON-01**: no constituye una evidencia de despliegue operativo ni de cumplimiento de las métricas.

![Iteración 4 — Vista de despliegue](https://drive.google.com/uc?export=view&id=19M6ZPeeSqrQno7ygi9A7iFeyS8twe19e)

[Ver la vista de despliegue en Google Drive](https://drive.google.com/file/d/19M6ZPeeSqrQno7ygi9A7iFeyS8twe19e/view)

### Registro de decisiones arquitectónicas

- **[ADR-007 — Distribución global mediante CDN y GLB](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-007-cdn-glb.md):** separación entre distribución de recursos estáticos y enrutamiento global de solicitudes dinámicas.
- **[ADR-008 — Optimización móvil mediante Mobile BFF](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/blob/main/docs/adr/ADR-008-mobile-bff.md):** adaptación de respuestas y consolidación de datos para las necesidades del cliente móvil.

**Consecuencias positivas previstas:** menor latencia potencial de descarga de recursos estáticos, menor volumen inicial de datos móviles, menos solicitudes necesarias para construir ciertas pantallas y mayor flexibilidad para distribuir tráfico internacional.

**Consecuencias negativas y compromisos:** mayor costo y complejidad de infraestructura, necesidad de coordinación entre regiones, políticas de caché e invalidación y mantenimiento de los contratos y transformaciones del BFF.

## Paso 7: Analizar el diseño y revisar el objetivo

### Verificación contra drivers, métricas y restricciones

| Driver o restricción | Evaluación de diseño | Evidencia pendiente |
| --- | --- | --- |
| **QA-02 — Respuesta web < 800 ms** | Abordado mediante GLB, proximidad regional y enrutamiento del API Gateway. | Medición de tiempos de respuesta extremo a extremo bajo cargas representativas. |
| **QA-03 — FCP móvil < 1,4 s** | Abordado mediante CDN, *Data Trimming*, consolidación en BFF y *Lazy Loading*. | Medición real de FCP en dispositivos y condiciones de red representativos. |
| **QA-10 — Distribución global** | Abordado mediante CDN, GLB y regiones alternativas saludables. | Comparaciones de latencia geográfica y pruebas de indisponibilidad de una región. |
| **CON-01 — SaaS/Cloud** | Resuelto a nivel de diseño al proponer despliegue multirregión sobre nube pública. | Verificación operativa del despliegue si forma parte del alcance del prototipo. |

En consecuencia, el **objetivo de diseño de la iteración queda abordado arquitectónicamente**, pero el cumplimiento de los atributos de calidad **permanece pendiente de validación**. Incorporar tácticas de rendimiento no demuestra automáticamente los tiempos objetivo.

### Riesgos residuales y trade-offs

1. **Invalidación de caché perimetral (CDN):** se requieren políticas de expiración (TTL) e invalidación; existe riesgo de servir versiones antiguas mientras se propagan actualizaciones.
2. **Costo y complejidad del GLB y de múltiples regiones:** coordinar servicios y datos incrementa la complejidad operativa respecto de un despliegue centralizado.
3. **Mantenimiento del Mobile BFF:** el componente especializado exige mantener contratos y transformaciones adicionales, evitando duplicar lógica de negocio.
4. **Peticiones secundarias y estados de carga (Lazy Loading):** diferir reservas posteriores a los primeros tres días reduce la carga inicial, pero exige gestionar nuevas solicitudes y estados de espera en el cliente.

### Pendientes de validación

- Evaluar el tamaño de respuestas generales frente a respuestas adaptadas por el Mobile BFF.
- Comparar la cantidad de solicitudes necesarias para visualizar la pantalla inicial con y sin BFF.
- Medir el FCP móvil y la latencia web bajo condiciones representativas.
- Evaluar latencia desde distintas regiones y el comportamiento de conmutación cuando una región no está disponible.

---

**Referencia de diseño:** Informe de arquitectura de Trotamundos, *ADD — Iteración 4: Optimización del Rendimiento Móvil y Distribución Global*, en correspondencia con ADR-007 y ADR-008.  
**Última actualización documental de esta página propuesta:** 2026-11-22.

> **Nota sobre imágenes:** Las URL `drive.google.com/uc?export=view&id=...` intentan mostrar el PNG incrustado en GitHub Wiki. Si GitHub no lo carga, utilizar el enlace alternativo a Drive o alojar las imágenes en el propio repositorio para obtener enlaces directos estables.
