### Fase 3 — Primer modelo temporal

Objetivo: predecir p95/p99 futuro.

Modelos recomendados para empezar:

| Nivel                  | Modelo                  | Motivo                               |
| ---------------------- | ----------------------- | ------------------------------------ |
| Baseline simple        | XGBoost / Random Forest | rápido, entendible                   |
| Deep learning inicial  | LSTM / GRU              | fácil de implementar                 |
| Mejor opción académica | PatchTST / iTransformer | fuerte para multivariate time series |
| Foundation model       | TimesFM / Chronos       | probar sin entrenar desde cero       |

Yo empezaría así:

1. Baseline XGBoost.
2. Luego PatchTST o iTransformer.
3. Después comparar con TimesFM o Chronos.

Predicción:

```text
latency_p95_t+5
latency_p99_t+5
error_rate_t+5
slo_breach_t+5
```

Métricas de evaluación:

| Tarea           | Métricas                   |
| --------------- | -------------------------- |
| Forecasting     | MAE, RMSE, MAPE            |
| Brecha SLO      | Precision, Recall, F1, AUC |
| Alerta temprana | Lead time promedio         |
| Falsas alarmas  | False positive rate        |

---
