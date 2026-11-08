# Reflexión final

## Qué aprendí y qué me costó

- **Las tres señales se complementan.** Lo que más me quedó es el recorrido de la [correlación](Correlacion): la alerta dijo que algo fallaba, el log dijo en qué petición y la traza mostró en qué servicio nació el error. Ninguna de las tres habría bastado por sí sola.
- **Un dashboard aprovisionado es código.** En mi Grafana no aparecía el botón *Edit*, así que agregué los paneles nuevos directamente en `tienda.json`. Entendí que el dashboard no vive en Grafana sino en el repositorio, y que por eso queda versionado y reaparece al recrear el stack.
- **Detalles que cambian la lectura de un gráfico.** El eje Y autoajustado hacía ver una línea plana en ≈ 10 req/s como muy irregular; fijar el mínimo en 0 lo corrigió. También aprendí que PowerShell muestra mal las tildes de los logs de Docker hasta que se cambia la codificación de la consola a UTF-8.
- **Los tiempos de las alertas importan.** `for: 30s` y la ventana `[1m]` hacen que las alertas pasen por *Pending* antes de *Firing*, y que tarden uno o dos minutos en volver a *Inactive*. Para capturar cada estado tuve que tener todo preparado antes de provocar la falla.
- **Lo que me costó.** La primera construcción de la imagen tardó más de 9 minutos por la descarga de las imágenes base con mi conexión; la pausé y, al retomarla, el stack levantó sin problema.

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Un ejemplo de este taller

El **monitoreo** responde preguntas que ya conozco de antemano: ¿cuántas peticiones fallan?, ¿el p95 pasó de 500 ms? En el taller eso son las reglas `TasaDeErroresAlta` y `LatenciaP95Alta` y los paneles del método RED. Cuando activé el 30 % de fallas, la alerta me avisó que `inventario` estaba en ≈ 32 % de errores 5xx y `pedidos` en ≈ 20 %, pero no me dijo por qué.

La **observabilidad** es poder hacer preguntas nuevas a partir de los datos que el sistema ya produce. Para saber por qué falló un pedido concreto tomé el `traceId` de la línea `ERROR` del log de `pedidos`, lo busqué en los logs de `inventario` y abrí la traza en Jaeger. Así vi que la `InventarioNoDisponibleException` de `pedidos` era consecuencia de la `FallaSimuladaException` que se originó en `inventario`. Con la latencia pasó algo parecido: las alertas me dijeron que los dos servicios estaban lentos (≈ 0.80 s), y solo la traza mostró que 801 ms de los 802 ms se gastaron dentro de `inventario`.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

El promedio mezcla todas las peticiones y esconde las más lentas. El ejemplo de la guía lo muestra bien: 95 peticiones de 10 ms y 5 de 2 segundos dan un promedio de 110 ms, que no describe a ningún usuario real. El p95 es el valor por debajo del cual queda el 95 % de las peticiones, así que muestra lo que vive el 5 % más lento.

En el taller, el p95 normal fue de ≈ 3.4 ms en `pedidos` y ≈ 1 ms en `inventario`, y al agregar 800 ms al inventario ambos subieron a ≈ 0.8 s y cruzaron el umbral de 500 ms de la regla. Como en ese experimento todas las operaciones iban lentas, el promedio y el p95 se parecían; si solo una fracción de las peticiones hubiera sido lenta, el promedio habría quedado por debajo del umbral y el p95 no. Además, `histogram_quantile` solo se puede calcular porque la propiedad `percentiles-histogram` publica los *buckets* `_bucket`; sin esa línea solo habría conteo, suma y máximo.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son fallas del servicio sino errores del cliente o de la regla de negocio: el servicio funcionó bien al responder que el producto no existe (404) o que no hay stock (409). Un 5xx sí indica que el sistema falló, y es sobre lo que alguien tiene que actuar.

Tengo el dato en mis propias mediciones: en la consulta 7, k6 generó ≈ 232 pedidos `sin_stock` y ≈ 232 `producto_inexistente` en 5 minutos, o sea ≈ 1.5 peticiones por segundo. Frente a las ≈ 18.3 req/s de `pedidos`, eso sería cerca de un **8 %** (cálculo mío con esos valores). Si la alerta contara los 4xx, con tráfico completamente normal superaría el umbral del 5 % y estaría disparada todo el tiempo, y una alerta que siempre suena deja de ser útil. Con el filtro `status=~"5.."` el panel de errores estuvo en 0 % con tráfico normal y la alerta solo se disparó cuando provoqué las fallas.

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

El encabezado `traceparent` lo agrega el *RestClient.Builder* que Spring Boot autoconfigura y que se inyecta en el constructor. Con `RestClient.create()` el cliente se construye sin esa configuración: la llamada a `inventario` funcionaría igual y los pedidos se seguirían creando, pero saldría **sin el encabezado `traceparent`**.

Entonces `inventario` no sabría que forma parte de una traza existente y empezaría una nueva, con otro `traceId`. En Jaeger aparecerían **dos trazas separadas**, una por servicio, en lugar de la traza única de 3 spans y 2 servicios que vi en la captura 10. Eso tendría dos consecuencias prácticas en este mismo taller: no habría podido demostrar en la traza lenta que 801 de los 802 ms estaban en `inventario`, y la correlación del paso 7 se habría roto, porque el `traceId` del log de `pedidos` no aparecería en los logs de `inventario`.

## 5. ¿Qué tendríamos que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3?

Para llevar esto a nuestro proyecto del curso (CampusFix) seguiría la guía de "Cómo usar esta guía para tu proyecto":

1. **Dependencias en cada servicio:** Actuator, `micrometer-registry-prometheus` y `spring-boot-starter-opentelemetry` (o el SDK de OpenTelemetry y un cliente de Prometheus equivalente si algún servicio no es Java).
2. **Propiedades:** copiar las de `application.properties` (endpoints expuestos, etiqueta `application`, histograma de `http.server.requests`, muestreo y endpoint OTLP), ajustando el nombre de cada servicio.
3. **Propagar el contexto:** usar siempre los clientes HTTP autoconfigurados (`RestClient.Builder` o `WebClient.Builder`) en las llamadas entre servicios, por lo que vimos en la pregunta 4.
4. **Infraestructura:** copiar las carpetas `prometheus/` y `grafana/` y los servicios correspondientes del `docker-compose.yaml`, cambiando los *targets* de `prometheus.yml` por los del proyecto.
5. **Una métrica de negocio propia del dominio**, por ejemplo un contador de incidentes reportados por estado (es una idea mía, habría que definirla con el equipo).
6. **Tablero ligado al SLO del Corte 2:** latencia p95, tasa de error y *throughput* con el umbral del SLO como línea de referencia. El panel de SLO que hice en este taller (disponibilidad de `POST /api/pedidos`) es un buen punto de partida.
7. **Al menos una regla de alerta** sobre errores o latencia, con `for` para evitar falsas alarmas.
8. **Verificar** que las trazas en Jaeger atraviesan al menos dos componentes y que los logs llevan el `traceId`; opcionalmente, centralizar los logs con Loki.
