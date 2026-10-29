# Trotamundos — Wiki del Proyecto

Bienvenido a la documentación técnica de **Trotamundos**, una plataforma de gestión de viajes que centraliza reservas de vuelos, hoteles, alquiler de vehículos, trenes y autobuses en un único lugar.

Esta Wiki reúne la documentación arquitectónica del proyecto, las decisiones de diseño y los diagramas que describen la estructura del sistema y su evolución a lo largo del proceso de diseño.

## Visión general

El objetivo del proyecto es establecer una arquitectura sólida, escalable y desacoplada que permita centralizar las reservas de los usuarios, integrarse con servicios externos y facilitar la incorporación de nuevas funcionalidades.

El diseño se desarrolla mediante la metodología **Attribute-Driven Design (ADD 3.0)**, priorizando los requerimientos funcionales, los atributos de calidad y las restricciones que condicionan las decisiones arquitectónicas.

## Arquitectura y evolución del diseño

El diseño arquitectónico se organiza en cuatro iteraciones, cada una enfocada en refinar aspectos específicos del sistema.

| Sección | Objetivo principal |
| --- | --- |
| [Introducción y visión general](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Introduccion) | Presentar el propósito, el alcance y el contexto general de Trotamundos. |
| [Iteración 1 — Arquitectura de referencia](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1) | Definir la estructura macro, los componentes principales y sus mecanismos de comunicación. |
| [Iteración 2 — Capa de datos y analítica](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2) | Aislar el procesamiento analítico mediante CDC, un pipeline de transformación y un almacén de datos OLAP. |
| [Iteración 3 — Integración B2B y soporte](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3) | Incorporar adaptadores, una Capa Anti-Corrupción (ACL), mecanismos de resiliencia y controles de acceso granular. |
| [Iteración 4 — Rendimiento móvil y distribución global](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4) | Optimizar la carga inicial mediante CDN, enrutamiento global, Mobile BFF y carga progresiva. |

## Documentación del proyecto

### Arquitectura del sistema

- [Visión general de la arquitectura](Arquitectura-del-Sistema)
- [Diagrama de contexto](Diagrama-de-Contexto)
- [Diagramas de componentes y conectores](Diagramas-Arquitectónicos)
- [Arquitectura de despliegue](Arquitectura-de-Despliegue)

### Requerimientos y atributos de calidad

- [Requerimientos funcionales y casos de uso](Requerimientos-Funcionales)
- [Atributos de calidad y restricciones](Atributos-de-Calidad-y-Restricciones)

### Proceso de diseño

- [Iteración 1 — Arquitectura de referencia](Iteración-1)
- [Iteración 2 — Capa de datos y analítica](Iteración-2)
- [Iteración 3 — Integración B2B y soporte](Iteración-3)
- [Iteración 4 — Rendimiento móvil y distribución global](Iteración-4)

### Decisiones arquitectónicas

- [Architecture Decision Records (ADR/MADR)](Decisiones-Arquitectónicas)

Esta sección reúne las decisiones de diseño, su contexto, las alternativas consideradas cuando corresponda y las consecuencias de su adopción.

### Validación e implementación

- [Prototipo y contratos de interfaces](Prototipo-y-Contratos)

Esta sección documenta la validación de la arquitectura mediante el prototipo ejecutable y el enfoque de *Spec-Driven Development*.

---

**Proyecto académico:** TPE — Diseño de Sistemas  
**Autores:** Rosani Nicolás y Saide Felipe