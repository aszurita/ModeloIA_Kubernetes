Fase 1 — Reproducir RCAEval

Objetivo: tener una base científica funcionando.

Pasos:

Clonar RCAEval.
Instalar Python 3.12.
Descargar datasets RE1, RE2 y RE3.
Ejecutar baseline BARO.
Guardar resultados Top-5.
Documentar métricas base.

Comando base:

git clone https://github.com/phamquiluan/RCAEval.git
cd RCAEval
python3.12 -m venv env
source env/bin/activate
pip install -e .[default]
python -m pytest tests/test.py::test_basic

RCAEval muestra un ejemplo donde BARO devuelve un Top-5 de causas como emailservice_mem, recommendationservice_mem, cartservice_mem, checkoutservice_latency, etc.

Entregable de esta fase:
Un notebook llamado:

01_reproduce_rcaeval_baseline.ipynb