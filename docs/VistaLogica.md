# Vista Lógica

## Objetivo

La vista lógica muestra cómo está organizado internamente el Sistema Inteligente de Movilidad Urbana. En ella se representan los principales módulos que conforman el sistema y la forma en que interactúan para cumplir con las funciones requeridas.

## Diagrama

```mermaid
flowchart LR

Usuario[Usuario]
App[Aplicación Móvil]

GT[Gestión del Tráfico]
GS[Gestión de Semáforos]
GR[Gestión de Rutas]
GSE[Gestión de Sensores]
GA[Gestión de Alertas]
ADM[Administración del Sistema]

BD[(Base de Datos)]

Mapas[Servicios Externos]

Usuario --> App

App --> GR
App --> GT
App --> GA

GSE --> GT
GT --> GS
GT --> GR
GT --> GA

GR --> Mapas
GA --> App

GT --> BD
GS --> BD
GR --> BD
GSE --> BD
GA --> BD
ADM --> BD
```

## Componentes

- Aplicación móvil.
- Gestión del tráfico.
- Gestión de semáforos.
- Gestión de rutas.
- Gestión de sensores.
- Gestión de alertas.
- Administración del sistema.
- Base de datos.
- Servicios externos.

## Explicación

En esta vista se observa cómo se organiza el sistema por módulos. El usuario accede a la información mediante la aplicación móvil, la cual se comunica con los módulos encargados de gestionar el tráfico, calcular rutas y mostrar alertas. La información capturada por los sensores es procesada por el sistema para controlar los semáforos, generar notificaciones y almacenar los datos en la base de datos. Además, el sistema puede consultar servicios externos, como mapas, para ofrecer información más completa y actualizada.