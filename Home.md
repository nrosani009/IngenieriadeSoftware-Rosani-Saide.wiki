<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Trotamundos — Wiki del Proyecto</span></h1><p><span>Bienvenido a la documentación técnica de </span><strong><span>Trotamundos</span></strong><span>, una plataforma de gestión de viajes que centraliza reservas de vuelos, hoteles, alquiler de vehículos, trenes y autobuses en un único lugar.</span></p><p><span>Esta Wiki reúne la documentación arquitectónica del proyecto, las decisiones de diseño y los diagramas que describen la estructura del sistema y su evolución a lo largo del proceso de diseño.</span></p><h2><span>Visión general</span></h2><p><span>El objetivo del proyecto es establecer una arquitectura sólida, escalable y desacoplada que permita centralizar las reservas de los usuarios, integrarse con servicios externos y facilitar la incorporación de nuevas funcionalidades.</span></p><p><span>El diseño se desarrolla mediante la metodología </span><strong><span>Attribute-Driven Design (ADD 3.0)</span></strong><span>, priorizando los requerimientos funcionales, los atributos de calidad y las restricciones que condicionan las decisiones arquitectónicas.</span></p><h2><span>Arquitectura y evolución del diseño</span></h2><p><span>El diseño arquitectónico se organiza en cuatro iteraciones, cada una enfocada en refinar aspectos específicos del sistema.</span></p>
Sección | Objetivo principal
-- | --
Introducción y visión general | Presentar el propósito, el alcance y el contexto general de Trotamundos.
Diagrama de contexto | Representar el sistema, sus actores externos y sus principales interacciones.
Iteración 1 — Arquitectura de referencia | Definir la estructura macro, los componentes principales y sus mecanismos de comunicación.
Iteración 2 — Capa de datos y analítica | Aislar el procesamiento analítico mediante CDC, un pipeline de transformación y un almacén de datos OLAP.
Iteración 3 — Integración B2B y soporte | Incorporar adaptadores, una Capa Anti-Corrupción (ACL), mecanismos de resiliencia y controles de acceso granular.
Iteración 4 — Rendimiento móvil y distribución global | Optimizar la carga inicial mediante CDN, enrutamiento global, Mobile BFF y carga progresiva.

<h2><span>Documentación del proyecto</span></h2><h3><span>Arquitectura del sistema</span></h3><p><span>Esta sección reúne los diagramas y las descripciones que permiten comprender la estructura general de Trotamundos, sus componentes y sus relaciones.</span></p><ul><li><p><a href="https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view?usp=drive_link"><span>Diagrama de contexto</span></a></p></li><li><p><a href="https://drive.google.com/file/d/1I4ybIigrsQMI6_XA-z2QfeTHWUWtAA9a/view?usp=drive_link"><span>Diagrama arquitectónico — Iteración 1</span></a></p></li><li><p><a href="https://drive.google.com/file/d/1XBvkwKUHn6zD5S4Lr4t9dWVmjkhGgOPJ/view?usp=drive_link"><span>Diagrama arquitectónico — Iteración 2</span></a></p></li><li><p><a href="https://drive.google.com/file/d/1UFrkjGIoLVYsFEcaQkwZWQrj2MpgM2e3/view?usp=drive_link"><span>Diagrama arquitectónico — Iteración 3</span></a></p></li><li><p><a href="https://drive.google.com/file/d/1M7ireOVrEKnH8Y0pKDwBeemBvR-ZQIXh/view?usp=drive_link"><span>Diagrama arquitectónico — Iteración 4</span></a></p></li></ul><h3><span>Requerimientos y atributos de calidad</span></h3><p><span>Esta sección contempla los requerimientos funcionales, los casos de uso, los atributos de calidad y las restricciones que orientan las decisiones arquitectónicas del sistema.</span></p><h3><span>Proceso de diseño</span></h3><p><span>El proceso de diseño se organiza en cuatro iteraciones incrementales, siguiendo el enfoque ADD 3.0. Cada iteración refina la arquitectura a partir de los requerimientos y las necesidades de calidad identificadas.</span></p><ul><li><p><a href="https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1"><span>Iteración 1 — Arquitectura de referencia</span></a></p></li><li><p><a href="https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2"><span>Iteración 2 — Capa de datos y analítica</span></a></p></li><li><p><a href="https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3"><span>Iteración 3 — Integración B2B y soporte</span></a></p></li><li><p><a href="https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4"><span>Iteración 4 — Rendimiento móvil y distribución global</span></a></p></li></ul><h3><span>Decisiones arquitectónicas</span></h3><p><span>Esta sección documentará las decisiones de diseño, su contexto, las alternativas consideradas y las consecuencias de su adopción mediante </span><em><span>Architecture Decision Records</span></em><span> (ADR/MADR).</span></p><h3><span>Validación e implementación</span></h3><p><span>Esta sección documentará la validación de la arquitectura mediante el prototipo ejecutable y el enfoque de </span><em><span>Spec-Driven Development</span></em><span>.</span></p><div><hr></div><p><strong><span>Proyecto académico:</span></strong><span> TPE — Diseño de Sistemas</span><br><strong><span>Autores:</span></strong><span> Rosani Nicolás y Saide Felipe</span></p></body></html><!--EndFragment-->
</body>
</html># Trotamundos — Wiki del Proyecto

Bienvenido a la documentación técnica de **Trotamundos**, una plataforma de gestión de viajes que centraliza reservas de vuelos, hoteles, alquiler de vehículos, trenes y autobuses en un único lugar.

Esta Wiki reúne la documentación arquitectónica del proyecto, las decisiones de diseño y los diagramas que describen la estructura del sistema y su evolución a lo largo del proceso de diseño.

## Visión general

El objetivo del proyecto es establecer una arquitectura sólida, escalable y desacoplada que permita centralizar las reservas de los usuarios, integrarse con servicios externos y facilitar la incorporación de nuevas funcionalidades.

El diseño se desarrolla mediante la metodología **Attribute-Driven Design (ADD 3.0)**, priorizando los requerimientos funcionales, los atributos de calidad y las restricciones que condicionan las decisiones arquitectónicas.

## Arquitectura y evolución del diseño

El diseño arquitectónico se organiza en cuatro iteraciones, cada una enfocada en refinar aspectos específicos del sistema.

| Sección | Objetivo principal |
| --- | --- |
| [[Introducción y visión general](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Introduccion)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Introduccion) | Presentar el propósito, el alcance y el contexto general de Trotamundos. |
| [[Diagrama de contexto](https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view?usp=drive_link)](https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view?usp=drive_link) | Representar el sistema, sus actores externos y sus principales interacciones. |
| [[Iteración 1 — Arquitectura de referencia](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1) | Definir la estructura macro, los componentes principales y sus mecanismos de comunicación. |
| [[Iteración 2 — Capa de datos y analítica](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2) | Aislar el procesamiento analítico mediante CDC, un pipeline de transformación y un almacén de datos OLAP. |
| [[Iteración 3 — Integración B2B y soporte](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3) | Incorporar adaptadores, una Capa Anti-Corrupción (ACL), mecanismos de resiliencia y controles de acceso granular. |
| [[Iteración 4 — Rendimiento móvil y distribución global](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4) | Optimizar la carga inicial mediante CDN, enrutamiento global, Mobile BFF y carga progresiva. |

## Documentación del proyecto

### Arquitectura del sistema

Esta sección reúne los diagramas y las descripciones que permiten comprender la estructura general de Trotamundos, sus componentes y sus relaciones.

- [[Diagrama de contexto](https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view?usp=drive_link)](https://drive.google.com/file/d/1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK/view?usp=drive_link)
- [[Diagrama arquitectónico — Iteración 1](https://drive.google.com/file/d/1I4ybIigrsQMI6_XA-z2QfeTHWUWtAA9a/view?usp=drive_link)](https://drive.google.com/file/d/1I4ybIigrsQMI6_XA-z2QfeTHWUWtAA9a/view?usp=drive_link)
- [[Diagrama arquitectónico — Iteración 2](https://drive.google.com/file/d/1XBvkwKUHn6zD5S4Lr4t9dWVmjkhGgOPJ/view?usp=drive_link)](https://drive.google.com/file/d/1XBvkwKUHn6zD5S4Lr4t9dWVmjkhGgOPJ/view?usp=drive_link)
- [[Diagrama arquitectónico — Iteración 3](https://drive.google.com/file/d/1UFrkjGIoLVYsFEcaQkwZWQrj2MpgM2e3/view?usp=drive_link)](https://drive.google.com/file/d/1UFrkjGIoLVYsFEcaQkwZWQrj2MpgM2e3/view?usp=drive_link)
- [[Diagrama arquitectónico — Iteración 4](https://drive.google.com/file/d/1M7ireOVrEKnH8Y0pKDwBeemBvR-ZQIXh/view?usp=drive_link)](https://drive.google.com/file/d/1M7ireOVrEKnH8Y0pKDwBeemBvR-ZQIXh/view?usp=drive_link)

### Requerimientos y atributos de calidad

Esta sección contempla los requerimientos funcionales, los casos de uso, los atributos de calidad y las restricciones que orientan las decisiones arquitectónicas del sistema.

### Proceso de diseño

El proceso de diseño se organiza en cuatro iteraciones incrementales, siguiendo el enfoque ADD 3.0. Cada iteración refina la arquitectura a partir de los requerimientos y las necesidades de calidad identificadas.

- [[Iteración 1 — Arquitectura de referencia](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/iteracion_1)
- [[Iteración 2 — Capa de datos y analítica](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_2)
- [[Iteración 3 — Integración B2B y soporte](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_3)
- [[Iteración 4 — Rendimiento móvil y distribución global](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4)](https://github.com/nrosani009/IngenmieriadeSoftware-Rosani-Saide/wiki/Iteracion_4)

### Decisiones arquitectónicas

Esta sección documentará las decisiones de diseño, su contexto, las alternativas consideradas y las consecuencias de su adopción mediante *Architecture Decision Records* (ADR/MADR).

### Validación e implementación

Esta sección documentará la validación de la arquitectura mediante el prototipo ejecutable y el enfoque de *Spec-Driven Development*.

---

**Proyecto académico:** TPE — Diseño de Sistemas  
**Autores:** Rosani Nicolás y Saide Felipe