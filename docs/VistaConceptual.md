# Vista Conceptual

## Objetivo

La vista conceptual presenta una visión general de la arquitectura del Sistema Inteligente de Movilidad Urbana, mostrando los principales dominios del sistema y la relación entre ellos.

## Diagrama

```mermaid
graph LR

U[Usuarios]
S[Sensores Urbanos]
SC[Sistema Central]
SE[Servicios Externos]

U --> SC
S --> SC
SC --> SE
SE --> SC
SC --> U
```

## Explicación

Los usuarios interactúan con el sistema mediante aplicaciones móviles y el centro de control. Los sensores urbanos capturan información del entorno y la envían al sistema central, donde es procesada para gestionar el tráfico, calcular rutas, controlar semáforos y generar alertas. Finalmente, el sistema intercambia información con servicios externos como mapas, clima y organismos de emergencia para mejorar la toma de decisiones.