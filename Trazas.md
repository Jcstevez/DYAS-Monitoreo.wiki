# Trazas distribuidas con Jaeger

Las trazas de `POST /api/pedidos` se buscan en http://localhost:16686 con *Service* `pedidos` y *Operation* `http post /api/pedidos`. Jaeger no muestra trazas de `/actuator`, porque `TrazasConfig` las filtra antes de enviarlas.

## Traza normal

![Traza normal de POST /api/pedidos](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/10-jaeger-traza-normal.png)

La traza tiene **3 spans**, **2 servicios** y profundidad 3, con una duración total de **1.6 ms**:

| Span | Servicio | Duración | Qué representa |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | 1.6 ms | La petición que recibió `pedidos`. Es el span raíz. |
| `http post` | pedidos | ≈ 1.0 ms | La llamada saliente a inventario hecha con `RestClient`. |
| `http post /api/inventario/{producto}/reservas` | inventario | 152 µs | La misma petición vista desde `inventario`. Es hija de la anterior porque viajó con el encabezado `traceparent`. |

La diferencia entre el span `http post` de `pedidos` (≈ 1.0 ms) y el de `inventario` (152 µs) es el tiempo que se gasta en la red y en el manejo HTTP entre los dos contenedores, no en la lógica de negocio.

## Traza lenta (800 ms de latencia en inventario)

Con `latenciaMs=800` activo busqué las trazas con *Min Duration* de `700ms` y abrí una:

![Traza lenta de POST /api/pedidos](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/11-jaeger-traza-lenta.png)

| Span | Servicio | Duración |
|---|---|---|
| `http post /api/pedidos` | pedidos | 802 ms |
| `http post` | pedidos | 801 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | **801 ms** |

**Servicio responsable: `inventario`.** De los 802 ms de la petición, 801 ms los consume el span de `inventario`, que es el que tiene la latencia que inyecté; `pedidos` casi no aporta tiempo propio. Comparado con la traza normal, el span de `inventario` pasó de 152 µs a 801 ms, unas 5000 veces más, mientras que el resto de la traza prácticamente no cambió.

## Normal contra lenta

| | Traza normal | Traza lenta |
|---|---|---|
| Duración total | 1.6 ms | 802 ms |
| Span de `inventario` | 152 µs | 801 ms |
| Spans y servicios | 3 spans, 2 servicios | 3 spans, 2 servicios |

## Para discutir: ¿cómo sabría sin trazas dónde se fue el tiempo?

Con solo métricas vi que **los dos** servicios tenían el p95 por encima de 500 ms (≈ 0.80 s en `inventario` y ≈ 0.80 s en `pedidos`, según las dos alertas de latencia). Eso no dice dónde está el problema: `pedidos` se ve lento porque espera la respuesta de `inventario`, así que podría parecer que ambos fallan por su cuenta. La traza lo resuelve, porque muestra cuánto tiempo pasó dentro de cada span y deja claro que la causa está en `inventario`.
