### Fase 2 — Crear tu dataset unificado

Objetivo: convertir RCAEval en un formato propio.

Estructura recomendada:

```text
data/
  raw/
    rcaeval/
  processed/
    windows/
      train.parquet
      val.parquet
      test.parquet
  labels/
    incidents.csv
```

Formato de cada ventana:

| Campo                | Descripción        |
| -------------------- | ------------------ |
| `window_start`       | inicio de ventana  |
| `window_end`         | fin de ventana     |
| `service`            | microservicio      |
| `metric_name`        | métrica            |
| `metric_values`      | serie temporal     |
| `log_embedding`      | vector de logs     |
| `trace_features`     | features de trazas |
| `slo_breach_t+5`     | etiqueta futura    |
| `root_cause_service` | servicio raíz      |
| `root_cause_metric`  | métrica raíz       |
| `failure_type`       | tipo de fallo      |

Ventanas recomendadas:

```text
Input: últimos 10 minutos
Output: riesgo de brecha SLO en próximos 5 minutos
```

---
