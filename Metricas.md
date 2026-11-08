# Métricas con Prometheus

Todas las consultas se ejecutaron con k6 generando tráfico continuo (10 iteraciones por segundo) y se tomaron en la pestaña **Table** de http://localhost:9090/query.

## Targets en UP

Los dos servicios de la tienda, `pedidos:8081` e `inventario:8082`, aparecen en **UP** dentro del job `tienda`. Prometheus también aparece en UP porque se lee a sí mismo (job `prometheus`). Los dos endpoints de la tienda se leen en menos de 10 ms.

![Targets de Prometheus en UP](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/03-prometheus-targets.png)

## Consulta 3: Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 3](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/04-promql-3-rps.png)

| application | Resultado |
|---|---|
| inventario | ≈ 20.0 req/s |
| pedidos | ≈ 18.3 req/s |

**Interpretación:** es la **R** del método RED. `rate(...[1m])` convierte el contador en cuánto creció por segundo durante el último minuto, y `sum by (application)` suma todas las series de cada servicio. Excluyo `/actuator` para no contar las lecturas de Prometheus y de Docker, que no son tráfico de la tienda. `inventario` recibe más porque, además de las consultas de stock que le hace k6, atiende las reservas que le manda `pedidos`; en el dashboard se ve que cada una de esas dos rutas llega a ≈ 10 req/s.

## Consulta 6: Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![Consulta 6](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/06-promql-6-p95.png)

| application | p95 |
|---|---|
| inventario | ≈ 0.00096 s (≈ 1 ms) |
| pedidos | ≈ 0.0034 s (≈ 3.4 ms) |

**Interpretación:** es la **D** del método RED. El 95 % de las peticiones de `inventario` tarda menos de ≈ 1 ms y el 95 % de las de `pedidos` menos de ≈ 3.4 ms. `pedidos` es más lento porque su petición incluye la llamada HTTP a `inventario`. `histogram_quantile` estima el percentil a partir de los *buckets* (`le` es el límite superior de cada uno), que existen gracias a la propiedad `percentiles-histogram` de `http.server.requests`.

## Consulta 7: métrica de negocio (pedidos por resultado)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![Consulta 7](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/07-promql-7-pedidos.png)

| resultado | Pedidos en 5 minutos |
|---|---|
| confirmado | ≈ 2536 |
| sin_stock | ≈ 232 |
| producto_inexistente | ≈ 232 |

**Interpretación:** es una métrica propia del código (`Counter` `pedidos_total`, que Prometheus muestra con el sufijo `_total`). Dice cuántos pedidos de los últimos 5 minutos terminaron de cada forma. El script de k6 también genera pedidos de un producto sin stock y de uno que no existe, por eso `sin_stock` y `producto_inexistente` no son cero. Los valores traen decimales porque `increase` extrapola el crecimiento del contador a toda la ventana de 5 minutos.

## Consulta 5: Errors (tasa de errores 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Sin fallas activas esta consulta no devuelve ninguna serie, porque no existe ningún 5xx que dividir. La tomé en el paso 6, con el 30 % de errores activado en el inventario:

![Consulta 5](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/05-promql-5-errores.png)

| application | Fracción de peticiones 5xx |
|---|---|
| inventario | ≈ 0.293 (29.3 %) |
| pedidos | ≈ 0.177 (17.7 %) |

**Interpretación:** es la **E** del método RED, la fracción de peticiones que terminan en 5xx (0.05 equivale a 5 %). `inventario` queda cerca del 30 % que configuré con `tasaError=0.3`. `pedidos` también falla, porque responde 503 cuando `inventario` falla, pero en menor proporción: una parte de sus peticiones (las consultas `GET /api/pedidos/{id}`) no depende de `inventario`. Solo cuento los 5xx porque los 404 y 409 son errores del cliente o de la regla de negocio y no fallas del servicio; lo explico en la [Reflexión final](Reflexion-final).
