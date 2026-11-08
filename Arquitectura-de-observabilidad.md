# Arquitectura de observabilidad

## Diagrama del stack

Las flechas continuas indican quién inicia la comunicación hacia el servicio; las punteadas son las trazas, que los servicios **envían** (push) a Jaeger. Las métricas, en cambio, las **va a buscar** Prometheus (pull).

```mermaid
flowchart LR
    K6["k6 / curl<br/>(genera tráfico)"] -->|"POST /api/pedidos"| PED["pedidos :8081"]
    K6 -->|"GET /api/inventario/{producto}"| INV["inventario :8082<br/>(simulador de fallas)"]
    PED -->|"POST /api/inventario/{producto}/reservas<br/>con encabezado traceparent"| INV
    PED -.->|"spans por OTLP/HTTP :4318 (push)"| JAE["Jaeger :16686"]
    INV -.->|"spans por OTLP/HTTP :4318 (push)"| JAE
    PROM["Prometheus :9090<br/>reglas de alertas.yml"] -->|"GET /actuator/prometheus cada 5 s (pull)"| PED
    PROM -->|"GET /actuator/prometheus cada 5 s (pull)"| INV
    GRA["Grafana :3000"] -->|"consultas PromQL"| PROM
    GRA -->|"consulta por traceId"| JAE
```

## Qué hace cada componente

| Componente | Qué hace, con mis palabras |
|---|---|
| **pedidos** (8081) | Recibe los pedidos. Antes de confirmarlos le pide a inventario que reserve las unidades. Si inventario falla, responde 503. Publica sus métricas y envía sus trazas. |
| **inventario** (8082) | Guarda el stock en memoria y atiende las reservas. Tiene un simulador de fallas que permite agregarle latencia y errores 500 en caliente, que es lo que usé para probar las alertas. |
| **Actuator + Micrometer** | Actuator expone `/actuator/prometheus`; Micrometer es la API con la que el código crea métricas (`Counter`, `Gauge`, `Timer`) y se encarga de darles el formato que lee Prometheus. |
| **Prometheus** (9090) | Cada 5 segundos hace `GET /actuator/prometheus` a los dos servicios y guarda los valores en el tiempo. También evalúa las reglas de `alertas.yml` (`TasaDeErroresAlta` y `LatenciaP95Alta`). |
| **Grafana** (3000) | Dibuja las consultas PromQL en paneles. Las fuentes de datos (Prometheus y Jaeger) y el dashboard se cargan solos desde archivos del repositorio. |
| **OpenTelemetry + OTLP** | Es el estándar con el que cada servicio crea sus *spans* y los envía a Jaeger por HTTP, en el puerto 4318. |
| **Jaeger** (16686) | Recibe los spans y los junta por `traceId` para mostrar el recorrido completo de una petición con el tiempo de cada paso. |
| **k6** | Genera tráfico continuo (10 iteraciones por segundo) para que las métricas y los paneles tengan datos. Solo corre con `docker compose run`. |

## Cómo viaja una petición

1. k6 (o `curl`) envía `POST /api/pedidos` a `pedidos`.
2. `pedidos` abre un span, llama por HTTP a `inventario` y agrega el encabezado `traceparent` (estándar W3C Trace Context) con el `traceId`.
3. `inventario` lee ese encabezado y crea su propio span como hijo del anterior; por eso los tres spans quedan en la **misma traza**.
4. Cada servicio envía sus spans a Jaeger y, a la vez, Prometheus lee sus métricas cada 5 segundos.
5. Mientras hay una traza activa, Spring Boot agrega el bloque `[traceId-spanId]` a cada línea de log, que es lo que permite pasar del log a la traza.

## Los tres pilares en este taller

| Pilar | Herramienta | Pregunta que responde |
|---|---|---|
| Métricas | Micrometer, Prometheus y Grafana | ¿Cuántas peticiones hay, cuántas fallan y cuánto tardan? |
| Trazas | OpenTelemetry y Jaeger | ¿Por qué servicios pasó esta petición y dónde se demoró? |
| Logs | Logs de Spring Boot con `traceId` (`docker compose logs`) | ¿Qué pasó exactamente en esta petición? |

La métrica avisa que algo anda mal, la traza muestra en qué servicio y en qué paso, y el log explica el detalle del error. La página [Correlación](Correlacion) recorre ese ciclo con un caso real.

## Métricas propias del código

Además de las métricas HTTP y de la JVM que genera Spring Boot, el código define dos métricas de negocio:

- `pedidos_total` (*Counter*, con la etiqueta `resultado`): cuenta los pedidos según su resultado (`confirmado`, `sin_stock`, `producto_inexistente`, `error_inventario`).
- `inventario_stock` (*Gauge*, con la etiqueta `producto`): las unidades disponibles de cada producto.

## Propiedades que activan la instrumentación

Las propiedades están en `application.properties`, y las que más influyen son:

- `management.endpoints.web.exposure.include=health,info,prometheus`: expone `/actuator/prometheus`.
- `management.metrics.tags.application`: agrega la etiqueta `application` a todas las métricas, que es la que uso para separar `pedidos` de `inventario`.
- `management.metrics.distribution.percentiles-histogram.http.server.requests=true`: publica los *buckets* sin los que no se puede calcular el p95.
- `management.tracing.sampling.probability=1.0`: traza el 100 % de las peticiones (por defecto solo se traza el 10 %).
- `management.opentelemetry.tracing.export.otlp.endpoint`: a dónde se envían los spans (en Docker Compose, Jaeger).
