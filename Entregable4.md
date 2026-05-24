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
