# Monitoring Prometheus + Grafana + Node Exporter

Node Exporter expone las métricas del sistema en el puerto 9100, Prometheus las recolecta (scrape) periódicamente y las guarda, y Grafana las consulta para mostrarlas en paneles visuales.

`docker compose up -d`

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
