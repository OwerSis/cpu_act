# Aplicación y Análisis Comparativo de Modelos de Regresión (`cpu_act`)

**Universidad Nacional del Altiplano (UNA - Puno)**  
**Escuela Profesional de Ingeniería de Sistemas**  
**Curso:** Estructura de Datos Avanzadas  
**Estudiante:** Royer Apaza Quispe  

---

## Descripción del Proyecto

Estudio empírico y comparativo de **cinco modelos de regresión supervisada** aplicados al dataset **Computer Activity (`cpu_act` / `dataset_197.arff`)** — 8,192 registros y 21 variables de telemetría de sistema operativo — para predecir el porcentaje de tiempo de CPU en modo usuario (`usr`).

El proyecto analiza tanto el desempeño predictivo ($R^2$, RMSE, MAE, MSE) como el impacto de las **estructuras de datos internas** de cada algoritmo (matrices densas/SVD, KD-Tree, árbol binario CART, matriz de kernel/vectores de soporte y tensores de pesos neuronales) en el costo computacional.

---

## Estructura del Repositorio

```text
cpu_act/
├── dataset_197.arff                   # Dataset original DELVE (8,192 x 22, formato ARFF)
├── proyecto_regresion_cpu_act.ipynb   # Jupyter Notebook ejecutado y reproducible (random_state=42)
├── presentacion.html                  # Presentación ejecutiva 16:9 (exportable a PDF con Ctrl+P)
├── imagenes/                          # Gráficos exportados en alta resolución (300 DPI)
│   ├── 01_distribucion_usr.png
│   ├── 02_correlacion_top.png
│   ├── 03_comparativa_metricas.png
│   ├── 04_real_vs_predicho.png
│   ├── 05_analisis_errores.png
│   └── 06_costo_computacional.png
└── README.md
```

---

## Resumen de Resultados (Conjunto de Prueba, $n_{\text{test}} = 1{,}639$)

| Ranking | Modelo | Estructura Interna | $R^2$ | RMSE (%) | MAE (%) | MSE | Tiempo Fit (s) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | **ANNR** (`MLPRegressor (256, 128, 64)`) | Tensores / matrices densas de pesos (46,849 params) | **0.9755** | **2.7097** | **1.9418** | **7.3423** | 11.9007 |
| **2** | **SVMR** (`SVR RBF C=300, γ=0.01, ε=0.5`) | Matriz de Kernel RBF + 5,231 vectores de soporte | **0.9715** | **2.9245** | **1.9480** | **8.5527** | 4.8545 |
| **3** | **DTR** (`DecisionTreeRegressor max_depth=10`) | Árbol binario CART (881 nodos, 441 hojas) | 0.9649 | 3.2419 | 2.2181 | 10.5100 | 0.0582 |
| **4** | **KNNR** (`KNeighborsRegressor k=7, kd_tree`) | Árbol espacial KD-Tree (6,553 puntos) | 0.9255 | 4.7257 | 2.1979 | 22.3321 | 0.0310 |
| **5** | **Regresión Lineal** (`LinearRegression`) | Matrices densas y descomposición SVD | 0.7371 | 8.8765 | 5.9679 | 78.7925 | 0.0204 |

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
3. Abrir y ejecutar `proyecto_regresion_cpu_act.ipynb` (o abrirlo directamente en Google Colab).
4. Para visualizar la presentación, abrir `presentacion.html` en Chrome y presionar `Ctrl + P` → **Guardar como PDF** (con gráficos en segundo plano activados).
