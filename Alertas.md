# Alertas

Las reglas están en `prometheus/alertas.yml` y las evalúa Prometheus; se ven en http://localhost:9090/alerts. No modifiqué ni desactivé ninguna: las alertas se dispararon porque provoqué las fallas con el simulador del inventario.

## Las reglas

| Regla | Condición | `for` | Severidad |
|---|---|---|---|
| `TasaDeErroresAlta` | La fracción de peticiones 5xx de un servicio (sin contar `/actuator`) es mayor que 0.05 (5 %). Se evalúa por `application`. | 30 s | crítica |
| `LatenciaP95Alta` | El p95 de la latencia de un servicio (sin contar `/actuator`) es mayor que 0.5 s (500 ms). Se evalúa por `application`. | 30 s | advertencia |

El `for: 30s` hace que la condición tenga que mantenerse medio minuto antes de disparar, para no avisar por picos de pocos segundos. Cada regla tiene una instancia por servicio, porque agrupa por `application`.

Estado inicial, con las dos reglas en **Inactive**:

![Alertas en Inactive](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/10b-alertas-inactive-inicio.png)

## Ciclo de `TasaDeErroresAlta`

Activé el 30 % de errores en el inventario:

```powershell
curl.exe -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
```

**Pending.** Unos segundos después de que la ventana de 1 minuto refleja los errores, la regla pasa a *Pending* en las dos instancias. En la captura llevaban ≈ 25 s (`inventario`, con 13.7 % de errores) y ≈ 15 s (`pedidos`, con 7.0 %), ya por encima del umbral:

![TasaDeErroresAlta en Pending](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/12-alerta-errores-pending.png)

**Firing.** Después de mantener la condición durante los 30 s del `for`, pasa a *Firing*: `inventario` con ≈ 32.2 % de errores y `pedidos` con ≈ 20.0 %. Esta captura se corresponde con el panel *Tasa de errores 5xx* del dashboard en el mismo intervalo (ver [Dashboard](Dashboard)).

![TasaDeErroresAlta en Firing](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/13-alerta-errores-firing.png)

## Ciclo de `LatenciaP95Alta`

Cambié los errores por latencia. Cada llamada a `/api/fallas` reemplaza la configuración completa, así que los errores volvieron a 0 (y `TasaDeErroresAlta` terminó volviendo sola a Inactive):

```powershell
curl.exe -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
```

**Pending.** `inventario` entra en *Pending* con un p95 de ≈ 0.72 s, por encima del umbral de 0.5 s:

![LatenciaP95Alta en Pending](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/15a-alerta-latencia-pending.png)

**Firing.** `inventario` pasa a *Firing* con ≈ 0.80 s mientras `pedidos` sigue en *Pending* con ≈ 0.79 s, porque su llamada a `inventario` espera esos 800 ms:

![LatenciaP95Alta en Firing](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/15-alerta-latencia-firing.png)

Poco después las dos instancias están en *Firing*, con ≈ 0.80 s cada una y más de 2 minutos activas:

![LatenciaP95Alta en Firing en los dos servicios](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/15c-alerta-latencia-firing-ambos.png)

El panel *Latencia p95* del dashboard en el mismo intervalo sube de unos pocos milisegundos a ≈ 800 ms, por encima de la línea roja:

![Panel de latencia p95](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/15b-grafana-latencia-p95.png)

## Vuelta a la normalidad

Quité las fallas del inventario:

```powershell
curl.exe -s -X DELETE http://localhost:8082/api/fallas
```

Respondió `{"latenciaMs":0,"tasaError":0.0}`. Tras uno o dos minutos, que es lo que tarda la ventana `[1m]` en olvidar los datos anteriores, las dos reglas volvieron a **Inactive**:

![Alertas de nuevo en Inactive](https://raw.githubusercontent.com/Jcstevez/DYAS-Monitoreo/main/evidencias/16-alertas-inactive.png)

## Resumen del ciclo

| Regla | Inactive | Pending | Firing | Inactive |
|---|---|---|---|---|
| `TasaDeErroresAlta` | Captura 10b | Captura 12 | Captura 13 | Captura 16 |
| `LatenciaP95Alta` | Captura 10b | Captura 15a | Capturas 15 y 15c | Captura 16 |
