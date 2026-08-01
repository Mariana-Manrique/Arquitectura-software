# Fase 2. Análisis del Sistema

## Identificación de actores

Para que el Sistema Inteligente de Movilidad Urbana funcione correctamente, es necesario que interactúe con diferentes actores. Cada uno cumple un papel importante en el envío, procesamiento o consulta de la información.

### Actor 1. Usuario (Conductor o peatón)

Es la persona que utiliza la aplicación móvil para consultar las mejores rutas, conocer el estado del tráfico y recibir notificaciones sobre accidentes, congestiones o cualquier situación que pueda afectar su recorrido.

### Actor 2. Sistema de sensores

Está formado por cámaras, sensores de velocidad, GPS y otros dispositivos instalados en diferentes puntos de la ciudad. Su función es recopilar información del tráfico y enviarla al sistema para su análisis.

### Actor 3. Centro de control

Es el encargado de supervisar el funcionamiento del sistema, monitorear el estado de las vías, controlar los semáforos inteligentes y tomar decisiones cuando se presente alguna emergencia o inconveniente.

### Actor 4. Aplicación móvil

Es el medio por el cual los usuarios interactúan con el sistema. Desde allí pueden consultar rutas, recibir alertas y conocer información actualizada sobre la movilidad de la ciudad.

### Actor 5. Servicios externos

Son plataformas que proporcionan información adicional al sistema, como servicios de mapas, clima, transporte público y organismos de atención de emergencias.

---

# Funcionalidades principales

Las principales funciones que debe realizar el Sistema Inteligente de Movilidad Urbana son las siguientes:

- Monitorear el estado del tráfico en tiempo real.
- Recibir y procesar la información enviada por los sensores.
- Detectar congestiones, accidentes y otros incidentes.
- Controlar el funcionamiento de los semáforos inteligentes.
- Calcular la mejor ruta para los usuarios.
- Actualizar las rutas cuando cambien las condiciones del tráfico.
- Enviar alertas sobre accidentes, cierres de vías o congestiones.
- Compartir información con aplicaciones móviles y servicios externos.
- Almacenar información para futuras consultas y análisis.
- Permitir que el centro de control administre el sistema.

---

# Problemas que resuelve el sistema

Este sistema busca mejorar la movilidad de la ciudad ayudando a solucionar algunos de los problemas más comunes, entre ellos:

- Congestión vehicular en las principales vías.
- Demoras en los desplazamientos.
- Falta de coordinación entre los semáforos.
- Dificultad para detectar accidentes o incidentes rápidamente.
- Poca información disponible para los conductores y peatones.
- Respuesta lenta ante situaciones de emergencia.
- Uso poco eficiente de las vías de la ciudad.
- Falta de comunicación entre los diferentes sistemas relacionados con la movilidad.

---

# Restricciones del sistema

Para que el sistema funcione correctamente, es necesario tener en cuenta algunas condiciones o restricciones durante su diseño.

## Restricciones de tiempo real

La información del tráfico debe actualizarse en pocos segundos para que los usuarios reciban datos confiables y oportunos.

## Restricciones de disponibilidad

El sistema debe permanecer disponible la mayor parte del tiempo, ya que muchas personas dependen de él para movilizarse.

## Restricciones de rendimiento

Debe ser capaz de atender una gran cantidad de usuarios y procesar información de cientos o miles de sensores al mismo tiempo sin afectar su desempeño.

## Restricciones de seguridad

Toda la información que maneje el sistema debe estar protegida para evitar accesos no autorizados y garantizar la privacidad de los datos.

## Restricciones de escalabilidad

El sistema debe permitir agregar nuevos sensores, usuarios o servicios sin necesidad de realizar grandes cambios en su funcionamiento.

## Restricciones de interoperabilidad

Debe poder intercambiar información con otros sistemas, como aplicaciones de mapas, plataformas de transporte y servicios de emergencia.

## Restricciones de mantenimiento

La arquitectura del sistema debe facilitar la realización de actualizaciones, correcciones y mejoras sin afectar el funcionamiento de los demás componentes.