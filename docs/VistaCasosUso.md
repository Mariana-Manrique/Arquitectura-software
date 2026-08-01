# Vista de Casos de Uso

## Objetivo

La vista de casos de uso representa la interacción entre los actores y las funcionalidades principales del Sistema Inteligente de Movilidad Urbana.

## Diagrama

```mermaid
flowchart LR

Usuario([Usuario])
Centro([Centro de Control])
Sensores([Sistema de Sensores])
App([Aplicación Móvil])
Servicios([Servicios Externos])

UC1((Consultar ruta óptima))
UC2((Visualizar tráfico))
UC3((Recibir alertas))
UC4((Procesar datos de sensores))
UC5((Detectar congestión))
UC6((Gestionar semáforos))
UC7((Consultar mapas))
UC8((Administrar sistema))

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3

App --> UC1
App --> UC2
App --> UC3

Sensores --> UC4
UC4 --> UC5

Centro --> UC6
Centro --> UC8

Servicios --> UC7
```

## Explicación

En esta vista se puede observar cómo interactúan los diferentes actores con el sistema. El usuario utiliza la aplicación móvil para consultar la mejor ruta, revisar el estado del tráfico y recibir notificaciones cuando ocurre algún accidente o congestión. Al mismo tiempo, los sensores instalados en la ciudad envían información constantemente para que el sistema pueda analizar las condiciones de las vías.

Por otro lado, el centro de control se encarga de supervisar el funcionamiento del sistema y gestionar los semáforos inteligentes cuando es necesario. De esta manera, todos los actores trabajan en conjunto para mejorar la movilidad y ofrecer información actualizada a los usuarios.