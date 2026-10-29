# TPE Diseño de Sistemas

**Rosani Nicolas**  
**Saide Felipe**

## 1. Introducción y visión general del proyecto

### 1.1 Propósito del documento y del sistema

El presente documento describe la arquitectura de software del sistema Trotamundos, una plataforma web de gestión de viajes destinada a una empresa emergente (*startup*). Su propósito es centralizar en un único lugar las reservas de vuelos, hoteles, automóviles, trenes y autobuses, facilitando su organización y consulta desde una interfaz sencilla, disponible tanto en la web como en dispositivos móviles.

El trabajo busca definir y evaluar las principales decisiones arquitectónicas del sistema mediante la metodología **Attribute-Driven Design (ADD 3.0)**. Para documentar el proceso, se utilizan Registros de Decisiones Arquitectónicas (ADRs) siguiendo el formato MADR, junto con las vistas arquitectónicas de módulos, componentes y conectores, y despliegue. Finalmente, se desarrolla un prototipo ejecutable siguiendo el enfoque de *Spec-driven development*.

### 1.2 Alcance y contexto de operación

Trotamundos funciona en un entorno distribuido y requiere integrarse con distintos servicios externos y plataformas de terceros. La arquitectura debe contemplar los siguientes aspectos:

- **Escalabilidad y carga:** Se estima que la plataforma deberá soportar 15 millones de cuentas registradas y 2 millones de usuarios activos semanales. También debe adaptarse a los picos de tráfico que suelen producirse determinados días de la semana o ante imprevistos, como problemas climáticos y cancelaciones de vuelos.

- **Integración con proveedores de correo:** El sistema debe conectarse con Gmail y Outlook mediante protocolos seguros, como OAuth2 e IMAP, para detectar y extraer automáticamente la información de las reservas.

- **Integración con servicios de viaje:** Se requiere comunicación con aerolíneas, hoteles, empresas de alquiler de vehículos y otros medios de transporte mediante APIs y *webhooks*.

- **Soporte de la agencia de viajes:** La plataforma debe contar con un canal de comunicación B2B con la agencia preferida para resolver inconvenientes y gestionar situaciones complejas.

- **Compartición de itinerarios:** Los usuarios podrán compartir sus viajes con acompañantes o contactos autorizados, garantizando que la información solo sea accesible para las personas habilitadas.

- **Analítica de datos:** El sistema debe permitir exportar información y ejecutar consultas de mayor complejidad para analizar tendencias y cancelaciones, con vistas a su posible monetización.

### 1.3 Resumen de Architectural Drivers inmutables

Las decisiones arquitectónicas tomadas a lo largo de las iteraciones de ADD responden a un conjunto de drivers inmutables prefijados.

**Requerimientos funcionales primarios (UC):**

- **UC-01 (Ingesta de reservas):** Sincronización automática mediante escaneo de correos (*whitelist*) e integración con APIs externas.
- **UC-02 (Gestión manual):** Operaciones CRUD de reservas ingresadas manualmente por el usuario.
- **UC-03 (Ciclo de vida):** Integración con la agencia preferida del usuario para escalamiento de incidentes.
- **UC-04 (Soporte):** Integración con la agencia preferida del usuario para escalamiento de incidentes.
- **UC-05 (Analítica de datos):** Extracción de métricas de uso y tendencias de viaje sin degradar la interfaz de usuario.
- **UC-06 (Módulo avanzado):** Incorporación del módulo avanzado seleccionado.

**Escenarios de atributos de calidad críticos (QA):**

- **QA-01 (Performance / sincronización):** Presentación de reservas en la aplicación en menos de 5 minutos desde su emisión interna.
- **QA-02 (Performance / latencia web):** Tiempo de respuesta en la plataforma web inferior a 800 ms.
- **QA-03 (Performance / aplicación móvil):** Despliegue inicial de contenido (*First Contentful Paint*) en menos de 1,4 segundos.
- **QA-04 (Disponibilidad):** Operación global continua, con un máximo de 5 minutos de inactividad no planificada por mes (99,99 %).
- **QA-05 (Escalabilidad):** Capacidad para absorber incrementos drásticos de carga durante disrupciones masivas de viaje.
- **QA-06 / QA-07 (Interoperabilidad y seguridad):** Consumo seguro de datos mediante OAuth, permisos específicos de privacidad e integración estándar de APIs.

**Restricciones (CON) y preocupaciones arquitectónicas (CRN):**

- **CON-01 / CON-02:** Despliegue nativo en la nube (SaaS) y consumo de APIs de terceros sobre las que no se tiene control directo.
- **CON-03:** Enfoque de desarrollo basado en contratos (*Spec-driven development*).
- **CRN-01:** Establecimiento de la estructura macro inicial del sistema en un contexto *Greenfield*.
- **CRN-02:** Aislamiento del procesamiento analítico para proteger la latencia de la experiencia síncrona.

### 1.4 Marco metodológico: ADD 3.0 y gobernanza

Para transformar estos requerimientos en una arquitectura concreta, se adopta el proceso recursivo ADD 3.0, dividido en al menos cuatro iteraciones.

1. **Gobernanza de decisiones:** Cada decisión arquitectónica significativa será capturada en un archivo Markdown bajo el formato MADR (*Markdown Architectural Decision Records*) en el repositorio del proyecto.
2. **Representación por vistas:** La estructura resultante se documentará mediante vistas estáticas (módulos) y dinámicas (componentes y conectores, despliegue) para garantizar la trazabilidad entre requerimientos y diseño.
3. **Validación vía prototipo:** La arquitectura final se validará mediante un prototipo enfocado en verificar los contratos de las APIs e interfaces entre componentes.

### 1.5 Diagrama de contexto del sistema Trotamundos: alcance e interacciones externas

El siguiente diagrama de contexto representa los límites del sistema Trotamundos y sus principales interacciones con los actores y servicios externos identificados durante el análisis de requerimientos. Se destacan el usuario, los proveedores de correo electrónico, los servicios de viaje y la agencia preferida, estableciendo una visión general del entorno operativo del sistema sin profundizar en sus componentes internos.

![Diagrama_contexto](https://drive.google.com/uc?export=view&id=1Cq1HhJ0J4togGqIo-QxEc40Bnv5aDmZK)