# 💳 Detección de Fraude en Tiempo Real en Transacciones Bancarias

### Proyecto de Ciencia de Datos para la identificación de transacciones anómalas en entornos masivos mediante técnicas de clasificación desbalanceada.

---

## 📌 Descripción general

Este proyecto desarrolla un sistema de detección de fraude diseñado para procesar transacciones bancarias en tiempo real. Debido a la naturaleza extremadamente desbalanceada de estos datos (donde los fraudes son una minoría mínima), el sistema emplea técnicas avanzadas de remuestreo (SMOTE) y algoritmos de detección de anomalías para identificar patrones delictivos antes de que la transacción se complete.

---

## 🎯 Objetivo

Desarrollar un modelo de clasificación binaria altamente preciso capaz de diferenciar entre transacciones legítimas y fraudulentas, minimizando los falsos positivos y maximizando la detección de fraudes en entornos de alta transaccionalidad.

### Objetivos específicos
* **Aplicar** técnicas de balanceo de clases (SMOTE) para mitigar el sesgo del modelo.
* **Implementar** algoritmos de detección de anomalías para capturar nuevos patrones de fraude.
* **Optimizar** el modelo para una baja latencia en la toma de decisiones en tiempo real.

---

## ❗ Descripción del problema

El sector bancario enfrenta desafíos críticos en seguridad:
* **Desbalance extremo:** Los casos de fraude representan menos del 0.1% del volumen total, lo que dificulta que los modelos aprendan a detectarlos.
* **Latencia crítica:** La detección debe ocurrir en milisegundos sin afectar la experiencia del usuario.
* **Evolución del fraude:** Los atacantes cambian sus tácticas constantemente, requiriendo modelos que detecten anomalías fuera de los patrones históricos.

---

## ⚙️ Metodología paso a paso

1️⃣ **Recolección de datos:** Dataset masivo de transacciones (monto, ubicación, hora, ID de usuario, tipo de comercio).

2️⃣ **Limpieza y preparación:** Normalización de variables continuas y codificación de variables categóricas.

3️⃣ **Análisis exploratorio (EDA):** Visualización de la distribución de clases y detección de patrones temporales de fraude.

4️⃣ **Ingeniería de características:** Creación de variables de comportamiento (ej. frecuencia de transacciones en los últimos 30 min, distancia promedio).

5️⃣ **Entrenamiento:** Implementación de Isolation Forest para detección de anomalías y algoritmos de clasificación (XGBoost/LightGBM) con SMOTE.

6️⃣ **Evaluación:** Uso de métricas específicas para clases desbalanceadas (Precision-Recall AUC, F1-Score).

7️⃣ **Predicción:** Motor de inferencia listo para integración vía API en el core bancario.

---

## 🧰 Tecnologías utilizadas

* **Lenguaje:** Python
* **Modelado:** Pandas, Scikit-learn, XGBoost, imbalanced-learn (SMOTE)
* **Estadística:** Isolation Forest, Detección de anomalías
* **Visualización:** Plotly, Seaborn, Streamlit
* **Entorno:** Jupyter Notebook, Git

---

## 📊 Resultados y métricas

| Modelo | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| Random Forest (base) | 0.85 | 0.40 | 0.54 |
| XGBoost + SMOTE | 0.92 | 0.88 | 0.90 |
| **Isolation Forest + XGB** | **0.95** | **0.94** | **0.94** |

---

## 💼 Impacto para el sector empresarial

* **Reducción de pérdidas financieras:** Disminución directa en los costos por fraudes no detectados.
* **Protección de reputación:** Mejora en la confianza del cliente al proteger sus activos de forma proactiva.
* **Eficiencia operativa:** Reducción en la cantidad de transacciones enviadas a revisión manual innecesaria.
* **Toma de decisiones:** Capacidad para ajustar políticas de riesgo basadas en la detección de nuevos patrones de ataque en tiempo real.

## 🏗 Arquitectura general del sistema

```text
    Transacciones en tiempo real
              │
              ▼
   Ingesta de datos (Kafka / API)
              │
              ▼
 Procesamiento (SMOTE / Feature Engineering)
              │
              ▼
   Detección (Isolation Forest / XGBoost)
              │
              ▼
    Score de Riesgo (0.0 - 1.0)
              │
              ▼
  Aceptación / Bloqueo / Revisión
              │
              ▼
    Dashboard de Control (Streamlit)
