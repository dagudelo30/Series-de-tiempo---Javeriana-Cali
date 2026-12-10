# Clase 5 · Prophet

Series de tiempo con múltiple estacionalidad, puntos de cambio y *holidays*.
Análisis de Series de Tiempo · Pontificia Universidad Javeriana Cali · Felipe Palomino y Diego Agudelo.

<a href="https://colab.research.google.com/github/dagudelo30/Series-de-tiempo---Javeriana-Cali/blob/main/prophet/Prophet.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

| Archivo | Qué es |
|---|---|
| [`prophet_presentacion.html`](prophet_presentacion.html) | Presentación (30 láminas): modelo $y(t)=g(t)+s(t)+h(t)+\varepsilon_t$, tendencia lineal por tramos y logística, puntos de cambio, estacionalidad con Fourier, *holidays*, priors e hiperparámetros. Ejemplo con la demanda eléctrica horaria de Colombia (XM, 2017–2025). Flechas ← → para avanzar; `?static` en la URL la muestra como documento imprimible. |
| [`prophet_laboratorio.html`](prophet_laboratorio.html) | Laboratorio interactivo: **Simular** (construir una serie moviendo cada componente) y **Estimar** (360 ajustes reales de Prophet sobre la demanda diaria cambiando los hiperparámetros). |
| [`Prophet.ipynb`](Prophet.ipynb) | Caso práctico: visitas web con Pascua, Navidad y Black Friday. Exploración, descomposición, *holidays*, partición entrenamiento/prueba, puntos de cambio, validación con ventanas móviles, búsqueda con Optuna y pronóstico final. |
| `page_visits_assignment.csv` | Datos del caso: 1 827 días (2016-01-01 a 2020-12-31). |

Los dos HTML son autocontenidos (traen plotly y MathJax adentro): funcionan sin internet. Desde GitHub se ven abriéndolos con GitHub Pages o descargándolos; la vista de código de GitHub no los ejecuta.

## Ejecutar el notebook en local

```bash
cd prophet
uv sync
uv run --with jupyterlab jupyter lab   # o abrir Prophet.ipynb en VS Code con el entorno .venv
```

Sin `uv`: `pip install prophet optuna statsmodels scikit-learn matplotlib pandas`. En Colab no hace falta instalar nada a mano: la primera celda instala lo que falte.
