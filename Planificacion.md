Sí: yo haría **los dos**, pero el **primer MVP “wow”** debe ser Kubernetes/SLO, porque hay más datasets públicos, más GitHub reutilizable y se puede demostrar sin datos del banco.

## 1. Nombre fuerte del primer proyecto

**SLO-RCA Copilot: Predicción multimodal de brechas SLO y localización temprana de causa raíz en Kubernetes**

La idea no es solo decir “hay una anomalía”. El modelo debe responder:

> “En los próximos 5–10 minutos hay alta probabilidad de incumplir el SLO de latencia p95/p99. La causa probable está en `checkoutservice`, pod `checkout-7f9`, métrica `memory_usage`, con evidencia en logs y trazas.”

Eso es mucho más impactante que un dashboard común.

---

## 2. Qué GitHub sí conviene aprovechar

### A. RCAEval — base principal para RCA

Este es el repositorio más útil para empezar porque ya trae datasets, fallos etiquetados y baselines de root cause analysis. RCAEval incluye **9 datasets, 735 casos reales de fallos y 15 baselines reproducibles** para RCA en microservicios. Además, ya trae ejemplos con métricas, logs y trazas, y métodos como BARO, CausalRCA, MicroCause, TraceRCA y otros. ([GitHub][1])

**Qué usar de aquí:**

| Elemento               | Para qué sirve                                  |
| ---------------------- | ----------------------------------------------- |
| Datasets RE1, RE2, RE3 | Entrenar y evaluar detección + RCA              |
| `metrics.json`         | Series temporales por servicio/pod/métrica      |
| `logs.csv`             | Evidencia textual de fallos                     |
| `traces.csv`           | Camino de llamadas entre servicios              |
| `inject_time.txt`      | Momento exacto del fallo                        |
| Baselines              | Comparar tu modelo contra métodos ya publicados |

Este repo prácticamente te permite tener un primer demo sin inventar datos.

---

### B. AIOpsLab — para crear un laboratorio replicable

AIOpsLab es de Microsoft Research y sirve para desplegar microservicios, inyectar fallos, generar carga y exportar telemetría como métricas, logs y trazas. También está pensado para evaluar agentes AIOps en entornos reproducibles. ([Microsoft en GitHub][2])

**Qué usar de aquí:**

| Elemento           | Para qué sirve             |
| ------------------ | -------------------------- |
| Fault generator    | Crear fallos controlados   |
| Workload generator | Simular tráfico real       |
| Orchestrator       | Coordinar pruebas          |
| Telemetry exporter | Sacar métricas/logs/trazas |
| Benchmark suite    | Evaluar agentes AIOps      |

Este sería el “laboratorio” para que otros repliquen tu proyecto.

---

### C. Sock-Shop-Dataset — dataset liviano para arrancar

Sock Shop es útil porque es un sistema de microservicios clásico para demos de Kubernetes. RCAEval también usa Sock Shop como parte de sus datasets de evaluación. En RCAEval, los escenarios incluyen Online Boutique, Sock Shop y Train Ticket, con fallos como CPU, memoria, disco, delay, loss y socket. ([GitHub][1])

**Qué usar de aquí:**

| Elemento                         | Para qué sirve           |
| -------------------------------- | ------------------------ |
| Microservicios de e-commerce     | Demo entendible          |
| Chaos a nivel de contenedor/nodo | Simular incidentes       |
| Métricas por servicio            | Entrenar modelo temporal |
| Fallos etiquetados               | Evaluar detección y RCA  |

---

### D. AIOps Challenge 2020 — dataset extra

Este dataset contiene fallos con tiempo, tipo de fallo, localización, métricas de negocio, métricas de infraestructura y trazas. Es más antiguo, pero sirve como dataset adicional para validar que tu modelo no solo funciona con RCAEval. ([GitHub][3])

---

## 3. Arquitectura del modelo que yo implementaría

No intentaría entrenar un LLM gigante desde cero. Eso sería caro e innecesario. Haría un sistema híbrido:

```text
Métricas + Logs + Trazas + Topología K8s
              ↓
       Feature Builder
              ↓
Modelo temporal para predecir SLO
              ↓
Modelo de grafo para localizar causa raíz
              ↓
LLM/RAG para explicar la causa y sugerir acción
              ↓
Dashboard + API
```

### Componentes del modelo

| Componente            | Modelo recomendado                                          | Función                               |
| --------------------- | ----------------------------------------------------------- | ------------------------------------- |
| Predicción p95/p99    | PatchTST, iTransformer, TFT o TimesFM/Chronos como baseline | Predecir latencia futura              |
| Detección de anomalía | Autoencoder, Isolation Forest, Transformer temporal         | Detectar desviación                   |
| RCA                   | GNN + ranking Top-K o baselines RCAEval                     | Rankear servicio/pod/métrica culpable |
| Logs                  | LogBERT/Drain + embeddings                                  | Convertir logs en señales útiles      |
| Trazas                | Grafo de spans + agregación por servicio                    | Detectar propagación de fallos        |
| Explicación           | GPT-5.4 mini / GPT-5.5 / modelo local                       | Generar diagnóstico entendible        |

Para empezar, no usaría un LLM como predictor principal. Lo usaría como **capa de explicación**. El predictor debe ser numérico y evaluable.

---

## 4. Qué va a predecir exactamente

El MVP debe tener 3 salidas:

### Salida 1: Probabilidad de brecha SLO

```json
{
  "slo": "latency_p95 < 300ms",
  "horizon_minutes": 5,
  "risk_score": 0.87,
  "prediction": "SLO breach likely"
}
```

### Salida 2: Tipo de problema

```json
{
  "failure_type": "memory_saturation",
  "confidence": 0.81
}
```

Tipos iniciales:

| Tipo              | Ejemplo                        |
| ----------------- | ------------------------------ |
| CPU saturation    | CPU alta sostenida             |
| Memory saturation | riesgo OOM / degradación       |
| Network delay     | latencia entre servicios       |
| Packet loss       | pérdida de red                 |
| Disk I/O          | saturación de disco            |
| Socket error      | errores de conexión            |
| Code-level fault  | excepción o error lógico       |
| Pod restart storm | reinicios repetidos            |
| CrashLoopBackOff  | contenedor fallando al iniciar |

### Salida 3: Ranking de causa raíz

```json
{
  "top_root_causes": [
    {
      "rank": 1,
      "entity": "checkoutservice",
      "metric": "memory_usage",
      "score": 0.91
    },
    {
      "rank": 2,
      "entity": "cartservice",
      "metric": "latency_p95",
      "score": 0.74
    }
  ]
}
```

---

## 5. Métricas que necesitas recolectar

### Métricas de Kubernetes

| Categoría     | Métricas                                                  |
| ------------- | --------------------------------------------------------- |
| Pod/container | CPU, memoria, restarts, waiting reason, terminated reason |
| Nodo          | CPU, memoria, disco, red                                  |
| Scheduling    | pods pending, node pressure                               |
| Health        | ready, not ready, liveness/readiness failures             |
| Recursos      | requests, limits, throttling                              |
| Eventos       | OOMKilled, CrashLoopBackOff, FailedScheduling             |

`kube-state-metrics` expone métricas de estado de pods, contenedores, razones de espera/terminación y reinicios; cAdvisor exporta métricas de uso de CPU, memoria, filesystem y red por contenedor. ([arXiv][4])

### Métricas de SLO

| SLO                    | Métrica              |
| ---------------------- | -------------------- |
| Latencia               | p50, p95, p99        |
| Disponibilidad         | success rate         |
| Errores                | error rate 4xx/5xx   |
| Saturación             | CPU/memoria/disco    |
| Tráfico                | requests por segundo |
| Tiempo de recuperación | MTTR                 |
| Tiempo de detección    | MTTD                 |

Prometheus recomienda histograms para calcular cuantiles como p95/p99 de forma agregable entre réplicas. ([OpenAI Plataforma][5])

---

## 6. Paso a paso para terminar el primer modelo

### Fase 1 — Reproducir RCAEval

Objetivo: tener una base científica funcionando.

Pasos:

1. Clonar RCAEval.
2. Instalar Python 3.12.
3. Descargar datasets RE1, RE2 y RE3.
4. Ejecutar baseline BARO.
5. Guardar resultados Top-5.
6. Documentar métricas base.

Comando base:

```bash
git clone https://github.com/phamquiluan/RCAEval.git
cd RCAEval
python3.12 -m venv env
source env/bin/activate
pip install -e .[default]
python -m pytest tests/test.py::test_basic
```

RCAEval muestra un ejemplo donde BARO devuelve un Top-5 de causas como `emailservice_mem`, `recommendationservice_mem`, `cartservice_mem`, `checkoutservice_latency`, etc. ([GitHub][1])

**Entregable de esta fase:**
Un notebook llamado:

```text
01_reproduce_rcaeval_baseline.ipynb
```

---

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

### Fase 4 — Modelo de causa raíz

Objetivo: rankear el servicio/pod/métrica culpable.

Aquí usaría RCAEval como base.

Primero reproduce baselines:

```bash
python main.py --method baro --dataset re2-tt
python main.py --method circa --dataset re2-tt
python main.py --method microcause --dataset re2-tt
```

Luego implementas tu modelo:

```text
Graph Neural Network + temporal embeddings
```

Grafo:

```text
Nodo = servicio / pod / métrica
Arista = llamada entre servicios / dependencia / correlación temporal
```

Salida:

```text
Top-1, Top-3, Top-5 root cause
```

Métricas:

| Métrica | Para qué sirve                        |
| ------- | ------------------------------------- |
| Top@1   | si acierta la causa principal         |
| Top@3   | si la causa está entre las 3 primeras |
| Top@5   | métrica fuerte para demo              |
| MRR     | qué tan arriba aparece la causa       |
| Avg@5   | métrica usada en RCAEval              |

RCAEval ya reporta Avg@5 por tipo de fallo y dataset, así que puedes compararte contra resultados publicados. ([GitHub][1])

---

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

## 7. Infraestructura mínima

### Opción gratis/local

```text
Minikube o Kind
Prometheus
Grafana
OpenTelemetry Collector
Loki
Tempo/Jaeger
Python FastAPI
React dashboard
RCAEval datasets
```

Costo: **$0**, usando tu laptop.

### Opción nube barata

```text
AKS Free tier
VMs pequeñas
Grafana Cloud free tier
OpenAI API solo para explicación
```

AKS tiene un free tier donde no pagas el plano de control, pero sí los recursos subyacentes como máquinas virtuales. Microsoft indica que el free tier no está pensado para cargas grandes o alta disponibilidad. ([azure.microsoft.com][7])

Grafana Cloud tiene free tier para logs/traces con 50 GB al mes y Kubernetes Monitoring con 2,232 host hours + 37,944 container hours al mes. ([Grafana Labs][8])

---

## 8. Cómo aprovechar tus propios GitHub

Tu repo tipo **MVP_OGA-SUITE / OGA SUITE** no parece ser el modelo de IA en sí, pero sí puede ser una gran ventaja como **frontend empresarial**.

Yo lo reutilizaría así:

| Proyecto tuyo           | Uso en este nuevo proyecto                 |
| ----------------------- | ------------------------------------------ |
| OGA SUITE React         | Dashboard del SLO-RCA Copilot              |
| FastAPI base            | API de inferencia                          |
| Arquitectura BFF        | Capa entre frontend y modelo               |
| Auth Microsoft Entra ID | Login empresarial                          |
| QueryToPro / permisos   | Control de acceso a métricas o clusters    |
| Data governance UI      | Catálogo de servicios, owners y criticidad |

La ventaja es que no solo muestras un notebook. Muestras una **plataforma enterprise**:

```text
Login → Seleccionar cluster → Ver SLO → Riesgo futuro → Causa raíz → Recomendación → Evidencia
```

Eso se ve mucho más profesional.

---

## 9. Repositorio final que deberías crear

Nombre recomendado:

```text
SLO-RCA-COPILOT
```

Estructura:

```text
slo-rca-copilot/
  backend/
    app/
      main.py
      api/
        predict.py
        explain.py
        incidents.py
      models/
        slo_forecaster.py
        rca_ranker.py
        log_encoder.py
      services/
        prometheus_client.py
        llm_explainer.py
      schemas/
        prediction.py
    requirements.txt
    Dockerfile

  frontend/
    src/
      pages/
        Dashboard.jsx
        IncidentDetail.jsx
      components/
        SloRiskCard.jsx
        RootCauseRanking.jsx
        EvidencePanel.jsx
        TimelineChart.jsx
    Dockerfile

  ml/
    notebooks/
      01_reproduce_rcaeval_baseline.ipynb
      02_build_dataset_windows.ipynb
      03_train_slo_forecaster.ipynb
      04_train_rca_ranker.ipynb
    src/
      data_pipeline.py
      train_forecaster.py
      train_rca.py
      evaluate.py
    artifacts/
      slo_model.pkl
      rca_model.pkl

  infra/
    k8s/
      prometheus.yaml
      grafana.yaml
      otel-collector.yaml
      app-deployment.yaml
    docker-compose.yml

  docs/
    architecture.md
    model_card.md
    dataset_card.md
    demo_script.md

  README.md
```

---

## 10. Roadmap para terminarlo

### Semana 1 — Dataset y baseline

Resultado: RCAEval funcionando.

* Clonar RCAEval.
* Ejecutar BARO.
* Descargar RE1/RE2/RE3.
* Crear notebook de reproducción.
* Extraer métricas, logs y trazas.
* Crear dataset por ventanas.

### Semana 2 — Predictor SLO

Resultado: modelo que predice brecha SLO.

* Crear etiqueta `slo_breach_t+5`.
* Entrenar XGBoost baseline.
* Entrenar PatchTST/iTransformer si tienes tiempo.
* Evaluar MAE, RMSE, F1 y AUC.
* Guardar modelo.

### Semana 3 — RCA ranker

Resultado: modelo que devuelve Top-5 causas.

* Usar RCAEval como baseline.
* Crear ranking por servicio/métrica.
* Evaluar Top@1, Top@3, Top@5, MRR.
* Comparar contra BARO o MicroCause.

### Semana 4 — API + Dashboard

Resultado: demo profesional.

* FastAPI con endpoint `/predict`.
* Endpoint `/explain`.
* Frontend React.
* Página de incidente.
* Visualización de riesgo SLO.
* Panel de evidencia.
* Explicación con GPT-5.4 mini o modelo local.

---

## 11. El MVP exacto que debes construir primero

Haz esto:

```text
MVP 1:
Predicción de brecha SLO p95/p99 + Top-5 causa raíz usando RCAEval RE2.
```

No metas todavía AIOpsLab, AKS real ni PostgreSQL. Primero logra esto:

```json
{
  "service": "checkoutservice",
  "current_p95": 280,
  "predicted_p95_5min": 430,
  "slo_target": 300,
  "breach_probability": 0.87,
  "failure_type": "memory_saturation",
  "top_root_causes": [
    "checkoutservice_mem",
    "cartservice_latency",
    "recommendationservice_mem"
  ],
  "recommended_action": "increase memory limit and inspect checkoutservice OOM logs"
}
```

Cuando eso funcione, recién pasas al laboratorio real con AIOpsLab.

---

## 12. Segundo proyecto: base de datos

Después del Kubernetes MVP, haces:

**DB Incident Forecaster: predictor de incidentes PostgreSQL**

Predice:

| Problema             | Señales                        |
| -------------------- | ------------------------------ |
| Lock waits           | `pg_locks`, `pg_stat_activity` |
| Query lenta          | `pg_stat_statements`           |
| Saturación I/O       | `pg_stat_io`, disco            |
| WAL pressure         | `pg_stat_wal`                  |
| Replication lag      | `pg_stat_replication`          |
| Vacuum issue         | autovacuum logs                |
| Conexiones excesivas | active sessions                |
| Missing indexes      | secuencias de queries lentas   |

Pero este va segundo porque hay menos datasets públicos. Para empezar usarías DBPA + BenchBase, pero el impacto visual y demo es menor que Kubernetes.

---

## Veredicto final

El proyecto más fuerte es:

> **SLO-RCA Copilot: un sistema AIOps multimodal que predice brechas SLO p95/p99 y localiza la causa raíz en Kubernetes antes del incidente.**

Lo construiría con:

```text
RCAEval + AIOpsLab + Prometheus + OpenTelemetry + FastAPI + React + modelo temporal + RCA ranker + LLM explicativo
```

Y el orden correcto es:

```text
1. RCAEval baseline
2. Dataset por ventanas
3. Predictor SLO
4. RCA Top-5
5. Explicación con LLM
6. Dashboard enterprise
7. Laboratorio replicable con AIOpsLab
8. Versión 2 para PostgreSQL
```

Ese sí es un proyecto “wow”, porque no solo detecta problemas: **anticipa impacto, explica causa raíz y sugiere acción operativa**.

[1]: https://github.com/phamquiluan/RCAEval "GitHub - phamquiluan/RCAEval: [FSE'26, WWW'25, ASE'24] RCAEval: A Benchmark for Root Cause Analysis. · GitHub"
[2]: https://microsoft.github.io/AIOpsLab/ "AIOPSLAB"
[3]: https://github.com/NetManAIOps/AIOps-Challenge-2020-Data "GitHub - NetManAIOps/AIOps-Challenge-2020-Data: The published dataset of AIOps Challenge 2020 · GitHub"
[4]: https://arxiv.org/abs/2605.18755?utm_source=chatgpt.com "Operational Memory Architecture for Kubernetes:Preserving Causal Context Across the Evidence Horizon"
[5]: https://platform.openai.com/docs/pricing "Pricing | OpenAI API"
[6]: https://openai.com/api/pricing/ "OpenAI API Pricing | OpenAI"
[7]: https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/ "Pricing - Azure Kubernetes Service (AKS) | Microsoft Azure"
[8]: https://grafana.com/pricing/ "Grafana Pricing | Free, Pro, Enterprise
"
