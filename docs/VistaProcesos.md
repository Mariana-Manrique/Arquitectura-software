# Vista de Procesos

## Objetivo

La vista de procesos muestra cómo interactúan los diferentes componentes del Sistema Inteligente de Movilidad Urbana cuando un usuario solicita una ruta. Este diagrama permite entender el orden en que se comunican los módulos hasta obtener el resultado.

## Escenario modelado

Consulta de una ruta óptima.

## Diagrama

```mermaid
sequenceDiagram

actor Usuario
participant App as Aplicación Móvil
participant API as API Gateway
participant Rutas as Gestión de Rutas
participant Trafico as Gestión de Tráfico
participant Mapas as Servicio de Mapas

Usuario->>App: Solicita una ruta
App->>API: Envía origen y destino
API->>Rutas: Solicita cálculo de ruta
Rutas->>Trafico: Consulta estado del tráfico
Trafico-->>Rutas: Información del tráfico
Rutas->>Mapas: Consulta mapa y ubicación
Mapas-->>Rutas: Información geográfica
Rutas->>Rutas: Calcula la mejor ruta
Rutas-->>API: Ruta óptima
API-->>App: Envía resultado
App-->>Usuario: Muestra la ruta recomendada
```

## Participantes

- Usuario.
- Aplicación móvil.
- API Gateway.
- Gestión de Rutas.
- Gestión de Tráfico.
- Servicio de Mapas.

## Explicación

En este proceso, el usuario realiza una consulta desde la aplicación móvil para obtener la mejor ruta hacia su destino. La solicitud es enviada al sistema, donde el módulo de gestión de rutas consulta el estado del tráfico y la información de los mapas. Con estos datos, el sistema calcula la ruta más conveniente y envía el resultado nuevamente a la aplicación móvil para que el usuario pueda visualizarla.