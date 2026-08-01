# Especificación de Requisitos

## 1. Identificación de módulos funcionales

Para facilitar el desarrollo y la organización del Sistema Inteligente de Movilidad Urbana, el sistema se divide en varios módulos. Cada uno tiene una función específica y, en conjunto, permiten que el sistema funcione de manera ordenada, sea más fácil de mantener y pueda adaptarse a futuras mejoras.

### 1.1. Módulo de gestión del tráfico

Este módulo se encarga de monitorear el estado de las vías y analizar el flujo de vehículos en tiempo real. Además, permite identificar los niveles de congestión y mostrar información actualizada sobre el tráfico.

### 1.2. Módulo de gestión de semáforos

Su función es controlar los semáforos inteligentes y ajustar sus tiempos de acuerdo con la cantidad de vehículos que circulan por cada vía, con el fin de mejorar la movilidad.

### 1.3. Módulo de gestión de rutas

Este módulo ayuda a los usuarios a encontrar la mejor ruta para llegar a su destino, teniendo en cuenta factores como el tráfico, la distancia y los incidentes que puedan presentarse.

### 1.4. Módulo de gestión de sensores

Se encarga de recibir y administrar la información enviada por cámaras, sensores de velocidad, GPS y otros dispositivos ubicados en diferentes puntos de la ciudad.

### 1.5. Módulo de gestión de alertas

Su objetivo es generar notificaciones sobre accidentes, congestiones, cierres de vías o cualquier situación que pueda afectar la movilidad de los usuarios.

### 1.6. Módulo de aplicación móvil

Permite que los usuarios consulten rutas, revisen el estado del tráfico y reciban alertas directamente desde sus dispositivos móviles.

### 1.7. Módulo de integración externa

Este módulo permite que el sistema intercambie información con otros servicios, como mapas, aplicaciones del clima, transporte público y entidades de emergencia.

### 1.8. Módulo de administración del sistema

Está diseñado para que los administradores puedan gestionar usuarios, permisos, dispositivos, configuraciones y demás aspectos relacionados con el funcionamiento del sistema.

---

# 2. Requisitos funcionales

Los requisitos funcionales describen las principales acciones que el sistema debe ser capaz de realizar para cumplir con su objetivo.

## 2.1. Gestión del tráfico

- **RF01.** Monitorear el tráfico en tiempo real.
- **RF02.** Detectar zonas con congestión vehicular.
- **RF03.** Calcular la velocidad promedio en las diferentes vías.
- **RF04.** Mostrar el estado actual de las principales calles y avenidas.
- **RF05.** Guardar un historial de la información del tráfico.

## 2.2. Gestión de semáforos

- **RF06.** Controlar los semáforos de manera remota.
- **RF07.** Ajustar automáticamente los tiempos de los semáforos según el tráfico.
- **RF08.** Dar prioridad al paso de vehículos de emergencia.
- **RF09.** Detectar fallas en los semáforos.
- **RF10.** Permitir que el centro de control realice cambios manuales cuando sea necesario.

## 2.3. Gestión de rutas

- **RF11.** Calcular la mejor ruta entre un punto de origen y un destino.
- **RF12.** Tener en cuenta el tráfico al calcular las rutas.
- **RF13.** Actualizar las rutas cuando ocurra un incidente.
- **RF14.** Ofrecer rutas alternativas.
- **RF15.** Mostrar el tiempo estimado de llegada.

## 2.4. Gestión de sensores

- **RF16.** Recibir información enviada por los sensores.
- **RF17.** Verificar que los datos recibidos sean válidos.
- **RF18.** Detectar sensores que no estén funcionando correctamente.
- **RF19.** Registrar la ubicación de cada sensor.
- **RF20.** Almacenar temporalmente la información recibida.

## 2.5. Gestión de alertas

- **RF21.** Generar alertas por congestión.
- **RF22.** Generar alertas por accidentes o incidentes.
- **RF23.** Informar sobre cierres o restricciones en las vías.
- **RF24.** Enviar alertas a la aplicación móvil.
- **RF25.** Enviar alertas al centro de control.
- **RF26.** Clasificar las alertas según su nivel de importancia.

## 2.6. Aplicación móvil

- **RF27.** Permitir ingresar un origen y un destino.
- **RF28.** Mostrar la ruta recomendada.
- **RF29.** Mostrar información del tráfico en tiempo real.
- **RF30.** Recibir notificaciones sobre incidentes.
- **RF31.** Permitir reportar incidentes viales.

## 2.7. Integración externa

- **RF32.** Conectarse con servicios de mapas y geolocalización.
- **RF33.** Obtener información del clima.
- **RF34.** Integrar información del transporte público.
- **RF35.** Compartir información con los servicios de emergencia.
- **RF36.** Manejar los errores cuando algún servicio externo no esté disponible.

## 2.8. Administración del sistema

- **RF37.** Administrar usuarios.
- **RF38.** Asignar roles y permisos.
- **RF39.** Registrar nuevos sensores y dispositivos.
- **RF40.** Configurar parámetros del sistema.
- **RF41.** Guardar un registro de las acciones realizadas por los administradores.
- **RF42.** Consultar reportes históricos.

---

# 3. Requisitos no funcionales

Los requisitos no funcionales describen las características de calidad que debe cumplir el sistema para garantizar un buen funcionamiento.

## Disponibilidad

- **RNF01.** El sistema debe estar disponible la mayor parte del tiempo (99,9 % mensual).

## Rendimiento

- **RNF02.** Las consultas de rutas deben responder en menos de dos segundos.
- **RNF03.** La información enviada por los sensores debe procesarse en un máximo de cinco segundos.

## Escalabilidad

- **RNF04.** El sistema debe permitir agregar nuevos servicios cuando sea necesario.
- **RNF05.** Debe soportar el crecimiento de usuarios y dispositivos sin afectar el rendimiento.

## Seguridad

- **RNF06.** Toda la información debe transmitirse de forma segura.
- **RNF07.** Solo los usuarios autorizados podrán acceder al sistema.
- **RNF08.** Los datos importantes deben almacenarse de forma protegida.

## Tolerancia a fallos

- **RNF09.** El sistema debe seguir funcionando, aunque alguno de sus componentes presente fallas.
- **RNF10.** Debe contar con mecanismos de respaldo y recuperación de la información.

## Interoperabilidad

- **RNF11.** El sistema debe poder comunicarse correctamente con otros servicios.

## Mantenibilidad

- **RNF12.** El sistema debe ser fácil de actualizar y mantener.

## Usabilidad

- **RNF13.** La aplicación debe ser fácil de utilizar.
- **RNF14.** Las alertas deben ser claras y fáciles de entender.

## Auditabilidad

- **RNF15.** El sistema debe registrar los eventos importantes para facilitar futuras revisiones.

---

# 4. Priorización de requisitos

## Prioridad alta

- Monitorear el tráfico en tiempo real.
- Procesar la información enviada por los sensores.
- Detectar congestiones e incidentes.
- Calcular rutas óptimas.
- Controlar los semáforos inteligentes.
- Generar alertas.
- Garantizar la seguridad y disponibilidad del sistema.

## Prioridad media

- Integrar información del clima.
- Consultar datos históricos.
- Generar reportes administrativos.
- Integrar información del transporte público.
- Personalizar las notificaciones.

## Prioridad baja

- Agregar funciones de personalización.
- Generar análisis estadísticos avanzados.
- Integrar el sistema con nuevas plataformas en el futuro.

---

# 5. Criterios de aceptación

El sistema se considerará funcional cuando sea capaz de:

- Recibir información de los sensores.
- Mostrar el estado del tráfico en tiempo real.
- Detectar congestiones e incidentes.
- Calcular rutas entre un origen y un destino.
- Actualizar las rutas cuando cambie el tráfico.
- Enviar alertas a los usuarios y al centro de control.
- Administrar los semáforos inteligentes.
- Cumplir con los niveles de seguridad, disponibilidad y rendimiento establecidos.