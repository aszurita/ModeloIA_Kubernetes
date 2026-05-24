### Fase 5 — Capa LLM explicativa

Aquí sí entra GPT o un modelo local.

No le mandes todos los logs crudos. Mándale evidencia resumida:

```json
{
  "incident": "possible SLO breach",
  "risk_score": 0.87,
  "predicted_p95": 420,
  "slo_target_p95": 300,
  "top_root_causes": [
    "checkoutservice_memory_usage",
    "cartservice_latency",
    "paymentservice_error_rate"
  ],
  "evidence": {
    "metrics": ["memory increased 3.2x", "p95 latency rising"],
    "logs": ["OutOfMemory warning", "connection timeout"],
    "traces": ["checkout -> cart delay increased"]
  }
}
```

Respuesta esperada:

```text
Diagnóstico:
Existe alto riesgo de incumplimiento del SLO de latencia p95 en checkoutservice.

Causa probable:
Saturación de memoria en checkoutservice, propagando latencia hacia cartservice.

Acciones recomendadas:
1. Revisar memory limit del deployment.
2. Verificar incremento de heap.
3. Escalar réplica temporalmente.
4. Revisar logs de OOM antes del último restart.
```

Modelos que puedes usar:

| Modelo             | Uso                        | Costo                                    |
| ------------------ | -------------------------- | ---------------------------------------- |
| GPT-5.4 mini       | explicación barata y buena | $0.75 input / $4.50 output por 1M tokens |
| GPT-5.4            | mejor razonamiento         | $2.50 input / $15 output por 1M tokens   |
| GPT-5.5            | máxima calidad             | $5 input / $30 output por 1M tokens      |
| Llama / Qwen local | gratis en inferencia local | necesitas GPU o CPU fuerte               |

Los precios oficiales actuales de OpenAI indican GPT-5.5 a **$5.00/1M tokens input** y **$30.00/1M tokens output**, GPT-5.4 a **$2.50/1M input** y **$15.00/1M output**, y GPT-5.4 mini a **$0.75/1M input** y **$4.50/1M output**. ([OpenAI][6])

Mi recomendación: **usa GPT-5.4 mini para demo** y deja GPT-5.5 solo para diagnósticos complejos.

---
