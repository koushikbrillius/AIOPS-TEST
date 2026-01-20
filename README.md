# SmartDine Kitchen Radar Wall (Lesson 7) — From Scratch

This is a minimal, runnable lab that demonstrates **advanced observability**:
- **Metrics** → Prometheus (histograms + counters)
- **Logs** → Loki (file-scraped via Promtail)
- **Traces** → Jaeger (exported via OpenTelemetry Collector)
- **Change Signals** → `/change` + `/changes` (and logged)

## Prereqs
- Docker Desktop (or Docker Engine) with Compose

## Run
```bash
docker compose up -d --build
```

Open:
- Kitchen API health: http://localhost:5101/health
- Prometheus:       http://localhost:9090
- Grafana:          http://localhost:3000  (admin / admin)
- Jaeger:           http://localhost:16686

## Generate traffic (baseline)
```bash
# Baseline requests (promo OFF; change_id=MENU-200)
./scripts/baseline_traffic.sh
```

## Introduce a bad change + traffic
```bash
# Switch to "bad change" (v1.4) + emit change event
./scripts/apply_bad_change.sh

# Generate traffic again (east should go slow + more refunds)
./scripts/baseline_traffic.sh
```

## Useful queries
### Prometheus (PromQL)
p95 prep time per region:
```promql
histogram_quantile(
  0.95,
  sum(rate(smartdine_prep_time_ms_bucket[2m])) by (le, region, change_id)
)
```

refund rate (per min):
```promql
sum(rate(smartdine_refunds_total[2m])) by (region, reason, change_id) * 60
```

### Grafana Explore → Loki
Search for change + refunds:
- `CHANGE_EVENT`
- `REFUND_TAG`

Tip: logs contain `trace_id`. Copy it and search in Jaeger.

### Jaeger
Service: `kitchen-api`
Operation: `GET /order`
Look for slow span: `kitchen_prep`

## Reset to baseline
```bash
./scripts/reset_baseline.sh
```
