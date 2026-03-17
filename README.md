# api-gateway

Este proyecto es un API Gateway construido con Spring Cloud Gateway.

## Requisitos

- Java 11 o superior
- Maven 3.2 o superior

## Endpoints

Este API Gateway expone las siguientes rutas:

- **Clima:** `/clima/**`
  - Redirige las peticiones al servicio de clima definido por `CLIMA_SERVICE_URL`.
- **Hora:** `/hora/**`
  - Redirige las peticiones al servicio de hora definido por `HORA_SERVICE_URL`.
## Configuración

La aplicación se configura mediante variables de entorno. Se requieren las siguientes variables:

- `SERVER_PORT`: El puerto en el que se ejecutará el API Gateway.
- `CLIMA_SERVICE_URL`: La URL del servicio de clima.
- `CLIMA_PATH`: La ruta que se reenviará al servicio de clima (por ejemplo, `/weather`).
- `HORA_SERVICE_URL`: La URL del servicio de hora.
- `HORA_PATH`: La ruta que se reenviará al servicio de hora (por ejemplo, `/time`).
- `EUREKA_URL`: La URL del servidor Eureka.
