# ADD Iteración 4: Optimización del Rendimiento Móvil y Distribución Global

## Paso 1: Revisar entradas (review inputs)

### Propósito del diseño (Design purpose)
Establecer la estructura táctica y los patrones de acceso a datos en el cliente móvil para optimizar el rendimiento percibido y la eficiencia de renderizado, garantizando un despliegue inicial inferior a 1.4 segundos y un tiempo de respuesta de la plataforma inferior a 800 ms durante la presentación de reservas.

### Requerimientos funcionales primarios (Primary Functionality - UC)
*   **UC-03:** Visualización de panel de viajes en aplicación móvil.

### Escenarios de atributos de calidad primarios (Quality attributes - QA)
*   **QA-02:** Latencia web < 800ms.
*   **QA-03:** App móvil FCP (First Contentful Paint) < 1.4 segundos.
*   **QA-08:** Operación internacional multi-región.

### Restricciones (Constraints - CON)
*   **CON-01:** Despliegue nativo en la nube / SaaS.

### Preocupaciones Arquitectónicas (Architectural concerns - CRN)
*(No se especificaron nuevas preocupaciones para esta iteración, se mantienen las globales del proyecto referidas a latencia física y disponibilidad regional).*

---

## Paso 2: Establecer objetivo de la iteración
Diseñar la topología de red externa y refinar la entrega de datos (*payloads*) desde el API Gateway hacia el cliente móvil. 

El propósito es mitigar la latencia física de la red de telecomunicaciones y el tiempo de renderizado del dispositivo para garantizar matemáticamente un FCP sub-segundo a nivel global.

---

## Paso 3: Elegir elementos a refinar
Se seleccionan para esta iteración:
1.  **La App Móvil (Frontend).**
2.  **El Módulo de Autorización y Delegación (API Gateway / BFF).**
3.  **La Topología de Despliegue de Red Externa** (nueva introducción).

---

## Paso 4: Elegir conceptos de diseño que satisfagan los Drivers

*   **Content Delivery Network (CDN) / Edge Caching:** Para cumplir QA-03 y QA-08, los recursos estáticos (logos de aerolíneas, íconos, imágenes de hoteles, scripts base) se cachean en nodos perimetrales (*Edge locations*) distribuidos globalmente, acercándolos físicamente al dispositivo celular.
*   **Global Load Balancer (GLB) / Geo-Routing:** Táctica de infraestructura SaaS (CON-01) que detecta la ubicación física del celular del viajero mediante su IP/GPS (QA-08) y enruta la solicitud de datos dinámicos al clúster de "Trotamundos" más cercano.
*   **Backend for Frontend (BFF) con Reducción de Payload (Data Trimming):** El API Gateway se divide lógicamente. El "Mobile BFF" pre-procesa el JSON del itinerario recortando cualquier atributo que no sea estrictamente necesario para la primera pantalla (ej. descarta historiales de viajes pasados o IDs internos). Menos kilobytes a transferir equivalen a un FCP más rápido (QA-03).
*   **Paginación / Lazy Loading:** Patrón de diseño de UI/API donde la app móvil solicita únicamente los próximos 3 días de viaje para el renderizado inicial, cargando el resto del itinerario en segundo plano.

---

## Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces

*   **App Móvil (Frontend):** Renderiza el contenido prioritario del itinerario y aplica *Lazy Loading* para cargar el resto en segundo plano. (Apunta a cumplir QA-03).
*   **Mobile BFF:** Reduce el tamaño del JSON, filtra los datos innecesarios y consolida solicitudes para acelerar la respuesta inicial. (Apunta a cumplir QA-02, QA-03).
*   **CDN / Edge Caching:** Distribuye recursos estáticos desde nodos cercanos al usuario, reduciendo la latencia de descarga. (Apunta a cumplir QA-03, QA-08).
*   **Global Load Balancer (GLB):** Enruta las solicitudes hacia la región disponible más adecuada según la proximidad y el estado de los servicios. (Apunta a cumplir QA-02, QA-08).
*   **API Gateway:** Gestiona la autenticación, autorización y distribución de solicitudes hacia el Mobile BFF. (Apunta a cumplir QA-02, QA-08).

![Iteracion_4](https://drive.google.com/uc?export=view&id=1M7ireOVrEKnH8Y0pKDwBeemBvR-ZQIXh)

---

## Paso 6: Esbozar vistas y registrar decisiones de diseño

Según el diseño lógico propuesto, la arquitectura incorpora una topología de distribución global orientada a optimizar la carga inicial de la aplicación móvil:

*   **Clientes y Distribución de Contenido:** La App Móvil obtiene recursos estáticos (imágenes, iconos y scripts) desde una CDN global, reduciendo la latencia de descarga.
*   **Enrutamiento Global:** El Global Load Balancer (GLB) dirige las solicitudes dinámicas hacia la región más adecuada según la proximidad y disponibilidad de los servicios.
*   **Acceso y Adaptación de Datos:** El API Gateway gestiona la autorización y deriva las solicitudes al Mobile BFF, que reduce el *payload* y devuelve únicamente los datos necesarios para la visualización inicial.
*   **Renderizado Progresivo:** La aplicación prioriza los próximos tres días de viaje y carga el contenido restante en segundo plano mediante *Lazy Loading*.

### Registro de Decisión (ADR-005): Optimización del Rendimiento Móvil y Distribución Global

*   **Contexto:** Se requiere reducir la latencia de acceso y el tiempo de renderizado inicial de la aplicación móvil para usuarios distribuidos globalmente.
*   **Decisión:** Implementar una CDN global, enrutamiento geográfico mediante GLB, un Mobile BFF con reducción de *payload* y carga progresiva de itinerarios.
*   **Consecuencias positivas:** Menor latencia en la descarga de recursos, reducción del tráfico transferido y renderizado inicial más rápido.
*   **Consecuencias negativas:** Mayor complejidad operativa, costos adicionales de infraestructura y necesidad de gestionar la caché y la disponibilidad entre regiones.

---

## Paso 7: Analizar el diseño y revisar el objetivo

La incorporación de la CDN, el *Global Load Balancer* y el *Mobile BFF* permite optimizar la distribución global de recursos y reducir el volumen de datos transferidos, contribuyendo al cumplimiento de la latencia web (**QA-02**) y el FCP de la app móvil (**QA-03**).

La estrategia de enrutamiento geográfico mejora el acceso regional (**QA-08**), mientras que el renderizado progresivo reduce drásticamente el tiempo de carga inicial de la aplicación móvil. **Objetivo cumplido.**