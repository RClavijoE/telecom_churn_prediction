# 📉 Predicción de Fuga de Clientes (Churn) — Interconnect

Modelo de **Machine Learning y Deep Learning** desarrollado para predecir la cancelación de contratos de clientes en el sector de telecomunicaciones (**Interconnect**), permitiendo al equipo de marketing diseñar campañas de retención focalizadas.

---

## 📋 Descripción del Proyecto

El operador de telecomunicaciones **Interconnect** busca anticipar qué clientes planean cancelar sus servicios para ofrecerles códigos promocionales y planes especiales antes de que abandonen la compañía. El objetivo técnico del proyecto es construir un modelo de clasificación binaria que maximice la métrica **AUC-ROC** y el **Recall** sobre clientes con riesgo de fuga.

---

## 🔍 Metodología y Pipeline de Datos

1. **Integración y Limpieza de Datos:**
   * Consolidación de 4 fuentes relacionales mediante `customerID`: contratos (`7,043` registros), datos demográficos (`7,043`), servicios de internet (`5,517`) y telefonía (`6,361`).
   * Creación de la variable objetivo binaria **`Canceled`** a partir de `EndDate` (identificando un desbalance de clases de ~3:1 entre `5,163` usuarios activos y `1,869` cancelados).
   * Ingeniería de características temporales: cálculo de la duración exacta del contrato en meses (**`ContractDuration`**) y depuración de registros sin cargos totales registrados (`7,032` clientes finales).

2. **Prevención de Fuga de Datos (*Data Leakage*) y Desbalanceo:**
   * División estratificada en entrenamiento (`80%`) y prueba (`20%`), ajustando `OrdinalEncoder` y `StandardScaler` exclusivamente sobre el conjunto de entrenamiento.
   * Implementación de **sobremuestreo (*upsampling* 3x)** aplicado estrictamente **dentro de cada pliegue (*fold*)** de `StratifiedKFold (k=5)` para evitar duplicados entre entrenamiento y validación.

3. **Modelado y Optimización:**
   * Evaluación comparativa de tres arquitecturas con y sin sobremuestreo: **Regresión Logística** (baseline), **Gradient Boosting (`CatBoostClassifier`)** y **Redes Neuronales Multicapa (`MLPClassifier`)** optimizadas mediante `GridSearchCV` y `RandomizedSearchCV`.

---

## 📊 Resultados Comparativos en Conjunto de Prueba

| Escenario | Algoritmo | CV Recall | CV AUC-ROC | Test Recall | Test AUC-ROC |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Sin Sobremuestreo** | CatBoost (Gradient Boosting) | 0.5144 | 0.8445 | 0.5348 | 0.8514 |
| **Sin Sobremuestreo** | Logistic Regression (Baseline) | 0.5478 | 0.8437 | 0.5615 | 0.8474 |
| **Sin Sobremuestreo** | Deep Learning (MLP) | 0.5980 | 0.8375 | 0.5321 | 0.8460 |
| **Con Sobremuestreo** | **CatBoost (Modelo Seleccionado)** | **0.8221** | **0.8468** | **0.8342** | **0.8544** |
| **Con Sobremuestreo** | Logistic Regression | 0.8154 | 0.8437 | 0.8209 | 0.8479 |
| **Con Sobremuestreo** | Deep Learning (MLP) | 0.8040 | 0.8423 | 0.7781 | 0.8446 |

### 💡 Hallazgos Clave del Negocio (*Top 10 Feature Importance*)
El modelo ganador (**CatBoost con sobremuestreo**) logró detectar al **83.42% de los clientes que realmente cancelan** con un **AUC-ROC de 0.8544**. El análisis de importancia relativa de variables reveló qué factores impulsan la cancelación:

1. **Tipo de contrato (`Type`):** 25.33% *(los contratos mes a mes concentran el mayor riesgo)*
2. **Duración del contrato (`ContractDuration`):** 19.14% *(los primeros meses son críticos para la retención)*
3. **Cargos mensuales (`MonthlyCharges`):** 9.83%
4. **Seguridad en línea (`OnlineSecurity`):** 7.78%
5. **Soporte técnico (`TechSupport`):** 6.46%
6. **Servicio de internet (`InternetService`):** 5.64%
7. **Cargos totales (`TotalCharges`):** 5.48%
8. **Método de pago (`PaymentMethod`):** 4.37%
9. **Facturación electrónica (`PaperlessBilling`):** 2.94%
10. **Servicio telefónico (`Phone`):** 2.25%

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3.9+
* **Machine Learning & Deep Learning:** CatBoost, Scikit-Learn (`LogisticRegression`, `MLPClassifier`, `RandomizedSearchCV`, `GridSearchCV`, `StratifiedKFold`)
* **Manipulación y Estadística:** Pandas, NumPy, SciPy
* **Visualización:** Matplotlib, Seaborn, Jupyter Notebook

---

## ⚙️ Instalación y Ejecución Local

1. Clona este repositorio:
   ```bash
   git clone https://github.com
   cd telecom-churn-prediction
   ```

2. Crea y activa un entorno virtual en Windows:
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Instala las dependencias:
   ```powershell
   pip install -r requirements.txt
   ```

4. Abre el notebook en Jupyter:
   ```powershell
   jupyter notebook
   ```
