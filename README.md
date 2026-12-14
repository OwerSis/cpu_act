# Aplicación y Análisis Comparativo de Modelos de Regresión (`cpu_act`)

**Universidad Nacional del Altiplano (UNA - Puno)**  
**Escuela Profesional de Ingeniería de Sistemas**  
**Curso:** Estructura de Datos Avanzadas  
**Docente:** Ing. Juarez Ruelas Jose Luis  
**Estudiante:** Royer Apaza Quispe  

---

## Descripción del Proyecto

Estudio empírico y comparativo de **cinco modelos de regresión supervisada** aplicados al dataset **Computer Activity (`cpu_act` / `dataset_197.arff`)** — 8,192 registros y 21 variables de telemetría de sistema operativo — para predecir el porcentaje de tiempo de CPU en modo usuario (`usr`).

El proyecto integra:
1. **Exploración y comportamiento real de los datos del problema** (`usr` frente a `freeswap`, `runqsz` y `vflt`, distribución asimétrica y matriz de correlación).
2. **Selección formal de hiperparámetros sin *data leakage*** mediante **Validación Cruzada ($K$-Fold CV)** y **`GridSearchCV`** exclusivamente sobre `X_train`.
3. **Interpretación geométrica de cómo entiende el problema cada modelo** (rectas, escalones, promedios locales y curvas suaves sobre datos reales) junto con diagnóstico de identidad ($y = x$) y residuales.
4. **Análisis asintótico del costo computacional (Notación Big-O)** independiente del hardware para entrenamiento e inferencia según las estructuras de datos internas.

---

## Estructura del Repositorio

```text
cpu_act/
├── dataset_197.arff                                                           # Dataset original DELVE (8,192 x 22, ARFF)
├── proyecto_regresion_cpu_act.ipynb                                           # Notebook ejecutado y reproducible (random_state=42)
├── presentacion.html                                                          # Presentación editorial 16:9 (14 slides, lista para PDF)
├── presentacion_cpu_act.pdf                                                   # Presentación exportada a PDF (14 páginas 16:9)
├── imagenes/                                                                  # 9 gráficos científicos a 300 DPI
│   ├── 01_distribucion_usr.png
│   ├── 02_comportamiento_datos.png
│   ├── 03_correlacion_top.png
│   ├── 04_ajuste_hiperparametros.png
│   ├── 05_comparativa_metricas.png
│   ├── 06_comprension_modelos.png
│   ├── 07_real_vs_predicho.png
│   ├── 08_analisis_errores.png
│   └── 09_complejidad_asintotica.png
└── README.md
```

---

## Resumen de Resultados (Conjunto de Prueba, $n_{\text{test}} = 1{,}639$)

| Pos. | Modelo (Hiperparámetros vía CV) | Estructura Interna | $R^2$ | RMSE (%) | MAE (%) | MSE | Complejidad Fit | Complejidad Pred |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.º** | **ANNR** (`MLP (128, 64, 32)`, ReLU, *early stopping*) | Matrices densas de pesos (13,185 params · 89 épocas) | **0.9753** | **2.7200** | **1.9172** | **7.3986** | `O(E·n·W)` | `O(W)` |
| **2.º** | **SVMR** (`SVR RBF`, `C=300`, `γ=0.01`, `ε=0.5`) | Matriz de Kernel RBF + 5,231 vectores de soporte | **0.9715** | **2.9245** | **1.9480** | **8.5527** | `O(n²·d)–O(n³)` | `O(n_sv·d)` |
| **3.º** | **DTR** (`CART`, `max_depth=10`) | Árbol binario (881 nodos · 441 hojas) | 0.9649 | 3.2419 | 2.2181 | 10.5100 | `O(d·n log n·h)` | `O(h)` |
| **4.º** | **KNNR** (`k=3`, `algorithm='kd_tree'`) | Árbol espacial KD-Tree (6,553 nodos) | 0.9397 | 4.2520 | 2.2184 | 18.0796 | `O(d·n log n)` | `O(log n)–O(d·n)` |
| **5.º** | **Regresión Lineal** (OLS / SVD) | Matrices densas y descomposición SVD | 0.7371 | 8.8765 | 5.9679 | 78.7925 | `O(n·d²)` | `O(d)` |

---

## Reproducibilidad

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/OwerSis/cpu_act.git
   cd cpu_act
   ```
2. Instalar dependencias:
   ```bash
   pip install numpy pandas scipy scikit-learn matplotlib seaborn jupyter
   ```
3. Ejecutar `proyecto_regresion_cpu_act.ipynb` (o abrir directamente en Google Colab).
4. Para visualizar o reexportar la presentación: abrir `presentacion.html` en Chrome y presionar `Ctrl + P` → **Guardar como PDF** (con gráficos en segundo plano activados).
