# Dashboard en Grafana

El dashboard **Tienda - Observabilidad** no se configuró a mano: Grafana lo carga al arrancar desde archivos del repositorio.

- `grafana/provisioning/datasources/datasources.yml` crea las fuentes de datos *Prometheus* y *Jaeger*.
- `grafana/provisioning/dashboards/dashboards.yml` indica de qué carpeta se cargan los dashboards.
- `grafana/dashboards/tienda.json` es el dashboard.

Así queda versionado en Git junto con el código y cualquiera que haga `docker compose up` obtiene el mismo resultado.

## Dashboard con tráfico de k6

Capturas tomadas con k6 generando tráfico, con la ventana de los últimos 15 minutos y actualización cada 5 segundos.

![Dashboard, parte superior](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/08-grafana-dashboard-1.png)

![Dashboard, parte inferior](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/08-grafana-dashboard-2.png)

## Qué muestra cada panel

| Fila | Panel | Qué muestra y cómo se lee |
|---|---|---|
| Tráfico HTTP (método RED) | **Peticiones por segundo** | La consulta 3: peticiones por segundo de cada servicio. Con k6 quedan estables en ≈ 20 req/s. |
| | **Tasa de errores 5xx** | La consulta 5, con una línea roja en el umbral del 5 %. Con tráfico normal está en 0 %. |
| | **Latencia p95** | La consulta 6, con una línea roja en 500 ms. En condiciones normales está entre 1 y 12 ms. |
| | **Peticiones por endpoint y código de estado** | La consulta 4: una serie por servicio, método, ruta y código HTTP. Sirve para distinguir un 404 o 409 (errores de negocio) de un 500 o 503 (fallas). |
| Métricas de negocio | **Pedidos por resultado (por minuto)** | La métrica propia `pedidos_total`: confirmados, sin stock, producto inexistente y, cuando hay fallas, `error_inventario`. |
| | **Stock del inventario** | El *Gauge* `inventario_stock`: las unidades que quedan de cada producto, que va bajando con los pedidos confirmados. |
| JVM (método USE) | **Memoria heap usada** | Memoria heap de cada JVM, con el patrón de diente de sierra típico del recolector de basura. |
| | **Uso de CPU del proceso** | `process_cpu_usage` de cada servicio. Con esta carga se mantiene por debajo del 2 %. |

## Paneles nuevos: fila "Retos del equipo"

Agregué una fila nueva con dos paneles, guardados en `grafana/dashboards/tienda.json`.

![Fila Retos del equipo](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/09-grafana-panel-nuevo.png)

### 1. Peticiones por URI en inventario

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

Es la consulta del paso 4 de la guía. Separa el tráfico de `inventario` por ruta: `/api/inventario/{producto}` (consulta de stock) y `/api/inventario/{producto}/reservas` (la reserva que le pide `pedidos`) están, cada una, en ≈ 10 req/s. Fijé el mínimo del eje Y en 0 porque, sin eso, Grafana ajustaba el eje entre 10 y 10.001 req/s y una línea casi plana parecía muy irregular.

### 2. SLO 99 %: disponibilidad de POST /api/pedidos (30 min)

```promql
100 * (1 - (sum(rate(http_server_requests_seconds_count{application="pedidos", method="POST", uri="/api/pedidos", status=~"5.."}[30m])) or vector(0)) / sum(rate(http_server_requests_seconds_count{application="pedidos", method="POST", uri="/api/pedidos"}[30m])))
```

Es el reto 5 (SLO). Muestra el porcentaje de peticiones `POST /api/pedidos` que **no** terminan en 5xx en los últimos 30 minutos, con el umbral en 99 %: verde si está en 99 % o más y rojo si cae por debajo. Cuenta como éxito todo lo que no sea 5xx: los 404 y 409 son errores del cliente, el servicio respondió bien. Con tráfico normal marca 100.00 % y, al activar el 30 % de errores en inventario, cayó a **96.10 %** y se puso en rojo:

![SLO en rojo](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/09b-panel-slo.png)

### Cómo quedaron guardados en el repositorio

En mi Grafana no aparecía el botón *Edit*, así que agregué los paneles directamente en `tienda.json`, copiando el formato de los paneles existentes. Inserté el texto nuevo al final del arreglo `panels` sin reformatear el resto del archivo: el cambio fueron 77 líneas agregadas y ninguna borrada. Grafana volvió a leer el archivo y mostró los paneles sin reiniciar. Más tarde recreé el stack desde cero para comprobar que siguen apareciendo:

![Paneles nuevos tras recrear el stack desde cero](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/21-grafana-recreado-desde-cero.png)

## El dashboard durante las fallas

**Con 30 % de errores en inventario.** El panel *Tasa de errores 5xx* cruza la línea roja del 5 %: `inventario` llega a ≈ 30 % y `pedidos` a ≈ 20 %, porque `pedidos` responde 503 cuando falla la reserva. En *Peticiones por endpoint* aparecen las series `inventario ... 500` y `pedidos POST /api/pedidos 503`.

![Panel de errores 5xx](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/14-grafana-errores-5xx.png)

En *Pedidos por resultado* aparece la serie `error_inventario`, la métrica de negocio que refleja la falla:

![Pedidos por resultado con error_inventario](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/14b-grafana-pedidos-error-inventario.png)

**Con 800 ms de latencia en inventario.** El panel *Latencia p95* salta de unos pocos milisegundos a ≈ 800 ms, muy por encima de la línea roja de 500 ms, y la tasa de errores vuelve a 0 porque cada llamada a `/api/fallas` reemplaza la configuración anterior:

![Panel de latencia p95](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/15b-grafana-latencia-p95.png)
