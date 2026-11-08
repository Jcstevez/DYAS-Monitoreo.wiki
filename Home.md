# Taller de Monitoreo y Observabilidad con Prometheus, Grafana y Jaeger

| | |
|---|---|
| **Curso** | Diseño y Arquitectura de Software, Universidad de La Sabana |
| **Autor** | Juan Camilo Estevez Otalora (trabajo individual) |
| **Correo institucional** | juanesot@unisabana.edu.co |
| **Repositorio** | [Jcstevez/DYAS-Monitoreo](https://github.com/Jcstevez/DYAS-Monitoreo), fork de [CesarAVegaF312/DYAS-Monitoreo](https://github.com/CesarAVegaF312/DYAS-Monitoreo) |
| **Realizado el** | 7 de noviembre de 2026 |

## Integrantes

- Juan Camilo Estevez Otalora, juanesot@unisabana.edu.co (el taller lo hice de forma individual).

## Propósito del taller

En este taller se instrumenta una tienda de dos servicios (`pedidos` e `inventario`, hechos con Java y Spring Boot) y se levanta, con un solo `docker compose up`, el stack con el que se puede saber si el sistema funciona y, cuando no funciona, encontrar la causa:

- **Métricas** con Micrometer, Prometheus y Grafana.
- **Trazas distribuidas** con OpenTelemetry y Jaeger.
- **Alertas** evaluadas por Prometheus.
- **Logs** correlacionados con las trazas mediante el `traceId`.

No me limité a mirar el sistema funcionando: con el simulador de fallas del servicio de inventario provoqué errores 5xx y latencia, y documenté qué mostró cada señal (métricas, alertas, logs y trazas) en cada caso.

## Contenido del Wiki

| Página | Qué contiene |
|---|---|
| [Arquitectura de observabilidad](Arquitectura-de-observabilidad) | Diagrama propio del stack y qué hace cada componente |
| [Métricas](Metricas) | Targets en UP y las consultas PromQL 3, 5, 6 y 7 con su resultado e interpretación |
| [Dashboard](Dashboard) | El dashboard con tráfico, cada panel explicado y los dos paneles nuevos que agregué |
| [Trazas](Trazas) | Traza normal y traza lenta, con el servicio responsable de la demora |
| [Alertas](Alertas) | El ciclo completo Inactive, Pending, Firing e Inactive de las dos reglas |
| [Correlación](Correlacion) | El recorrido métrica, log y traza con un mismo `traceId` |
| [Reflexión final](Reflexion-final) | Aprendizajes y respuesta a las cinco preguntas de la guía |

## Qué agregué sobre la plantilla

La plantilla del profesor ya traía las aplicaciones, el `docker-compose.yaml`, Prometheus con sus reglas, el dashboard base y el generador de tráfico k6. Lo que aporté yo:

- `integrantes.txt` con mis datos.
- La carpeta `evidencias/`, con las capturas numeradas en el orden en que las fui tomando.
- En `grafana/dashboards/tienda.json`: una fila nueva, **Retos del equipo**, con dos paneles: las peticiones por `uri` del servicio de inventario (paso 4 de la guía) y el SLO de disponibilidad del 99 % de `POST /api/pedidos` (reto 5).
- Este Wiki, con las consultas interpretadas, el análisis de las trazas, el ciclo de las alertas, la correlación y la reflexión.

No modifiqué ni desactivé ninguna regla de `prometheus/alertas.yml`: las alertas se dispararon porque provoqué las fallas, no porque cambiara las reglas.

## Verificación del repositorio y del stack

Pruebas unitarias con `mvn -B verify`: 47 pruebas, 0 fallos, umbral de cobertura cumplido y `BUILD SUCCESS`.

![mvn verify en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/01-mvn-verify.png)

Stack con `docker compose up -d --build`: `pedidos`, `inventario`, `prometheus` y `grafana` en `(healthy)` y `jaeger` en `Up`.

![docker compose ps](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/02-compose-ps.png)

## Cómo reproducirlo

```powershell
git clone https://github.com/Jcstevez/DYAS-Monitoreo.git
cd DYAS-Monitoreo
mvn -B verify
docker compose up -d --build
docker compose ps
# tráfico continuo, en otra terminal
docker compose run --rm -e DURACION=10m k6
```

| Herramienta | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana (usuario `admin`, contraseña `admin`) | http://localhost:3000 |
| Jaeger | http://localhost:16686 |

Para provocar y deshacer las fallas del inventario:

```powershell
curl.exe -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
curl.exe -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
curl.exe -s -X DELETE http://localhost:8082/api/fallas
```
