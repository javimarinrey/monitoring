# Monitoring Prometheus + Grafana + Node Exporter

Node Exporter expone las métricas del sistema en el puerto 9100, Prometheus las recolecta (scrape) periódicamente y las guarda, y Grafana las consulta para mostrarlas en paneles visuales.

`docker compose up -d`

Asigna prometheus_data/ al UID/GID 65534 (nobody:nogroup), que usa el contenedor de Prometheus:

`sudo chown -R 65534:65534 ./prometheus_data`

Si Grafana aún no arrancó o también da error de permisos al escribir, asígnalo al UID/GID 472 (usuario por defecto en la imagen oficial de Grafana):

`sudo chown -R 472:472 ./grafana_data`

## Prometheus
http://localhost:9090

## Grafana
http://localhost:3000

Credenciales iniciales de Grafana
`admin / admin` (modificar la constraseña por defecto)

Seleccionar como Data Sources: Prometheus
http://prometheus:9090 (estan en la misma red Docker)

Crear Dashboard:
Dashboards → New → Import, introduce el ID 1860
