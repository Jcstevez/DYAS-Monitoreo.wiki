# Correlación: de la métrica al log y a la traza

Con el 30 % de errores activado en el inventario recorrí el ciclo completo de diagnóstico, y los tres pasos se unen por el **`traceId`**.

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` pasó a *Firing* para `inventario` y `pedidos` (ver [Alertas](Alertas)) y el panel *Tasa de errores 5xx* superó el 5 %. Eso dice que algo falla, pero no qué ni dónde.

## 2. El log de `pedidos` dice qué pasó y en qué petición

Busqué la última línea `ERROR` de `pedidos` y extraje su `traceId`:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$linea = docker compose logs --since 5m pedidos | Select-String "ERROR" | Select-Object -Last 1
$linea.Line
$trace = [regex]::Match($linea.Line, '\[([0-9a-f]{32})-').Groups[1].Value
"TRACE ID: $trace"
```

![Log de pedidos con nivel ERROR](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/17-log-pedidos-error.png)

```text
pedidos-1  | 2026-11-08T00:00:10.552Z ERROR 1 --- [pedidos] [nio-8081-exec-5] [da28ef3923b1616f15f0912cf9022d68-32436af9a9caa758] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
```

El bloque `[traceId-spanId]` lo agrega Spring Boot. El **traceId** es `da28ef3923b1616f15f0912cf9022d68` y el spanId de este servicio es `32436af9a9caa758`. El log dice que `pedidos` falló porque el inventario respondió 500.

## 3. El log de `inventario` con el mismo traceId

Busqué ese mismo `traceId` en los logs del otro servicio:

```powershell
docker compose logs --since 5m inventario | Select-String $trace
```

![Log de inventario con el mismo traceId](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/18-log-inventario-traceid.png)

```text
inventario-1  | 2026-11-08T00:00:10.551Z ERROR 1 --- [inventario] [nio-8082-exec-7] [da28ef3923b1616f15f0912cf9022d68-f9af706fe2f4501c] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

El `traceId` es el mismo en los dos servicios y el spanId cambia (`f9af706fe2f4501c` en `inventario`), porque cada servicio registra su propio span. El error original está en `inventario` (la falla simulada) y `pedidos` solo lo propagó, un milisegundo después (las marcas de tiempo están en UTC: 00:00:10Z son las 7:00 p. m. de Bogotá).

## 4. La traza muestra el recorrido

Abrí la traza con ese `traceId` en Jaeger: `http://localhost:16686/trace/da28ef3923b1616f15f0912cf9022d68`.

![Traza con error en Jaeger](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/19-jaeger-traza-error.png)

Los **3 spans** aparecen marcados con el ícono rojo de error y, al desplegarlos, muestran la excepción de cada servicio:

| Span | Servicio | Excepción |
|---|---|---|
| `http post /api/pedidos` | pedidos | `InventarioNoDisponibleException` ("El inventario respondió 500") |
| `http post` | pedidos | `InventarioNoDisponibleException` |
| `http post /api/inventario/{producto}/reservas` | inventario | `FallaSimuladaException` ("Falla simulada en el servicio de inventario") |

El spanId `f9af706fe2f4501c` del span de `inventario` en Jaeger coincide con el del log, y el `32436af9a9caa758` del span raíz de `pedidos` también. Así los tres elementos (log de `pedidos`, log de `inventario` y traza) quedan enlazados por el mismo `traceId`.

## Conclusión del recorrido

| Señal | Qué respondió |
|---|---|
| **Métrica / alerta** | Algo falla: ≈ 32 % de errores 5xx en `inventario` y ≈ 20 % en `pedidos`. |
| **Log** | Qué pasó y en qué petición: `pedidos` falló porque el inventario respondió 500, y el mismo `traceId` en `inventario` muestra la falla simulada. |
| **Traza** | Dónde y por qué: el error nació en el span de `inventario` (`FallaSimuladaException`) y subió hasta la respuesta de `pedidos`. |

`ManejadorErrores` es el que hace posible esto: para los errores 5xx escribe el log y marca la petición como fallida tanto en la métrica (la etiqueta `exception`) como en la traza.
