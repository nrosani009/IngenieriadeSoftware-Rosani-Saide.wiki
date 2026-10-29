# Trotamundos — Wiki del Proyecto

Bienvenido a la documentación técnica de **Trotamundos**, una plataforma de gestión de viajes que centraliza reservas de vuelos, hoteles, alquiler de vehículos, trenes y autobuses en un único lugar.

Esta Wiki documenta la arquitectura del sistema, los requerimientos que orientan su diseño, las decisiones arquitectónicas y la evolución de la solución a lo largo de sus iteraciones.

## 1. Visión general

El objetivo del proyecto es establecer una arquitectura sólida, escalable y desacoplada que permita centralizar las reservas de los usuarios, integrarse con servicios externos y facilitar la incorporación de nuevas funcionalidades.

El diseño se desarrolla mediante la metodología **Attribute-Driven Design (ADD 3.0)**, utilizando los requerimientos funcionales, los atributos de calidad y las restricciones del sistema como base para las decisiones arquitectónicas.

## 2. Documentación arquitectónica

La documentación se organiza en los siguientes apartados, que reúnen las descripciones, los diagramas y los resultados del proceso de diseño.

| Documento | Descripción | Recursos |
|---|---|---|
| Introducción y visión general | Presenta el propósito, el alcance, el contexto y los requerimientos generales del sistema. | [Consultar documentación](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Introduccion) |
| Diagrama de contexto | Representa los límites del sistema, los actores externos y las principales interacciones con Trotamundos. | [Ver diagrama](https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view) |
| Iteración 1 — Arquitectura de referencia | Define la estructura macro del sistema, los componentes principales y sus mecanismos de comunicación. | [Documentación](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1) · [Diagrama](https://drive.google.com/file/d/1I4ybIigrsQMI6_XA-z2QfeTHWUWtAA9a/view) |
| Iteración 2 — Capa de datos y analítica | Incorpora una estrategia de procesamiento analítico desacoplada del entorno transaccional, mediante CDC, un pipeline de transformación y un almacén OLAP. | [Documentación](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2) · [Diagrama](https://drive.google.com/file/d/1XBvkwKUHn6zD5S4Lr4t9dWVmjkhGgOPJ/view) |
| Iteración 3 — Integración B2B y soporte | Define la integración con agencias externas mediante adaptadores, una Capa Anti-Corrupción (ACL), mecanismos de resiliencia y controles de acceso. | [Documentación](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3) · [Diagrama](https://drive.google.com/file/d/1UFrkjGIoLVYsFEcaQkwZWQrj2MpgM2e3/view) |
| Iteración 4 — Rendimiento móvil y distribución global | Aborda la optimización de la experiencia móvil y la distribución global mediante CDN, enrutamiento global, Mobile BFF y carga progresiva. | [Documentación](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4) · [Diagrama](https://drive.google.com/file/d/1M7ireOVrEKnH8Y0pKDwBeemBvR-ZQIXh/view) |

## 3. Evolución de la arquitectura

El proceso de diseño se desarrolla en cuatro iteraciones incrementales siguiendo ADD 3.0. Cada etapa parte de la arquitectura definida previamente e incorpora nuevas decisiones para responder a las necesidades funcionales y de calidad del sistema.

La evolución contempla la definición de la estructura general, el aislamiento de las cargas analíticas, la integración con agencias de viaje y la optimización del rendimiento y la distribución global.

## 4. Documentación complementaria

Como parte del desarrollo del proyecto, se contemplan los siguientes aspectos:

- **Decisiones arquitectónicas:** registro del contexto, las alternativas evaluadas y las consecuencias de las decisiones mediante *Architecture Decision Records* (ADR/MADR).
- **Validación e implementación:** validación de la arquitectura mediante un prototipo ejecutable y el enfoque de *Spec-Driven Development*.

Estos apartados se ampliarán a medida que avance el desarrollo y la validación de la solución.

---

**Proyecto académico:** TPE — Diseño de Sistemas  
**Autores:** Rosani Nicolás y Saide Felipe