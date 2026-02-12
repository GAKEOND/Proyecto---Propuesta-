# Nombre del Proyecto: EcoMove
## Sistema de Gestión de Micro-Movilidad Urbana

### 1. ¿De qué trata?
**EcoMove** es una plataforma integral diseñada para gestionar una flota de vehículos eléctricos compartidos (patines, bicicletas y scooters) en entornos urbanos. El sistema facilita a los usuarios finales la localización, renta y devolución de unidades a través de una aplicación móvil. Paralelamente, ofrece una infraestructura logística para que el personal de mantenimiento gestione de manera eficiente la **recarga de baterías** y la redistribución estratégica de la flota según la demanda.

### 2. Justificación Técnica (ADOO y Proceso Unificado)

Este proyecto es ideal para aplicar los conceptos de las disciplinas de **UP** y el diseño orientado a objetos:

* **Modelado de Negocio (Disciplina UP):** Permite analizar procesos operativos complejos y valiosos para el cliente, como la *"Ruta de Recolección de Vehículos con Batería Baja"* y protocolos de seguridad.
* **Diseño Centrado en la Arquitectura (Architecture-Centric):** Siguiendo los principios de **ADOO03**, el desarrollo se enfoca en mitigar riesgos técnicos críticos (como la sincronización GPS y pagos) mediante la estabilización de la arquitectura central en etapas tempranas.
* **Riqueza de Objetos (ADOO):** El sistema va más allá de un registro de datos, exigiendo una lógica de objetos avanzada:
    * **Herencia:** Clase base `Vehiculo` con especializaciones en `Scooter`, `BicicletaElectrica` y `Patin`.
    * **Polimorfismo:** Implementación del método `calcularTarifa()` que varía según el tipo de vehículo y condiciones de uso.
    * **Estados:** Gestión del ciclo de vida del objeto mediante estados como `Disponible`, `EnUso`, `Reservado`, `Mantenimiento` o `Extraviado`.



### 3. Plan de Desarrollo Iterativo (Siguiendo UP)
Se implementa un enfoque de **Timeboxing** con ciclos de 3 semanas, asegurando un desarrollo evolutivo e incremental:

| Iteración | Fase | Foco de Desarrollo | Resultado Esperado (Software Ejecutable) |
| :--- | :--- | :--- | :--- |
| **Iteración 1** | Elaboración | **Gestión de Riesgos:** Arquitectura de comunicación e IoT. | Desbloqueo funcional del vehículo y cambio de estado a `EnUso`. |
| **Iteración 2** | Elaboración/Construcción | **Valor al Cliente (Client-Driven):** Interfaz y geolocalización. | Mapa interactivo de unidades y cálculo automático de tarifas. |
| **Iteración 3** | Construcción | **Evolución del Sistema:** Módulos administrativos. | Sistema de suscripciones y gestión de reportes de daños. |



### 4. Actitud Ágil (Basada en ADOO04)
El proyecto se rige por la filosofía de **"Aceptar el cambio"**. Gracias al uso de la herencia y la abstracción, la arquitectura es flexible y evolutiva. Esto permite, por ejemplo, integrar nuevos tipos de transporte (como coches eléctricos) a mitad del ciclo de desarrollo sin necesidad de reestructurar el sistema completo, evitando el *feature creep* incontrolado y garantizando que el software entregado cumpla siempre con las necesidades cambiantes del mercado.
