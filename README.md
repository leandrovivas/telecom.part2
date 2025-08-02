# **Predicción de Churn de Clientes Telco 📈**

Hola, soy Leandro Vivas.  
Este proyecto forma parte de mi formación en Ciencia de Datos y tiene como objetivo la **predicción de la rotación (Churn)** de clientes en una empresa de telecomunicaciones, utilizando técnicas de **Machine Learning**.  

---

## 📊 Análisis y Modelado

El análisis se realizó sobre un conjunto de datos con información demográfica, servicios contratados, detalles de facturación y el estado de Churn de los clientes.  

### 🔑 Fases del Análisis:

1. **Carga y Limpieza de Datos:**  
   - Datos cargados desde una URL.  
   - Aplanamiento de columnas con estructuras de diccionario.  
   - Manejo de valores nulos en `TotalCharges`.  
   - Limpieza de la variable objetivo `Churn` para garantizar valores `0` y `1`.  

2. **Ingeniería y Transformación de Características:**  
   - Creación de la columna `Cuentas_Diarias`.  
   - Estandarización de variables binarias (`0` y `1`).  
   - Transformación de variables categóricas con **One-Hot Encoding**.  
   - Escalado de variables numéricas usando `StandardScaler`.  

3. **Modelado Predictivo:**  
   - Modelos evaluados:  
     - **Regresión Logística:** Modelo interpretable y eficiente.  
     - **Random Forest:** Modelo de ensamble robusto, capaz de capturar relaciones no lineales.  
   - División de datos en entrenamiento (80%) y prueba (20%) con estratificación en `Churn`.  

---

## ✅ Resultados Clave

La evaluación de modelos se centró en métricas críticas para problemas de clasificación desbalanceados, especialmente **Recall** y **ROC-AUC**.

| Modelo              | Accuracy | Precision (Churn=1) | Recall (Churn=1) | F1-Score (Churn=1) | ROC-AUC |
| :------------------ | :------- | :------------------ | :--------------- | :----------------- | :------ |
| **Regresión Logística** | **0.8026** | **0.6364** | **0.5428** | **0.5859** | **0.8440** |
| Random Forest       | 0.7847   | 0.6007              | 0.4866           | 0.5377             | 0.8195  |

**Conclusión:** El modelo de **Regresión Logística** obtuvo mejor rendimiento, destacándose en su capacidad para identificar clientes con riesgo de rotación (mayor Recall y ROC-AUC).  

---

## 🎯 Factores Clave del Churn

Análisis de importancia de características con Random Forest y coeficientes de Regresión Logística:


| Característica                        | Coeficiente (Dirección) | Impacto                                                                                                    |
| :------------------------------------ | :---------------------- | :--------------------------------------------------------------------------------------------------------- |
| **Antiguedad_Meses** | -1.43 (Negativo)        | Mayor antigüedad = Menor Churn. Factor más influyente para la retención.                         |
| **Tipo_Contrato_Two year** | -1.24 (Negativo)        | Contratos de dos años reducen drásticamente el Churn.                                              |
| Servicio_Telefono                   | -0.69 (Negativo)        | Tener servicio de teléfono está asociado con menor Churn.                                                  |
| Tipo_Contrato_One year              | -0.62 (Negativo)        | Contratos de un año reducen significativamente el Churn.                                   |
| Servicio_Internet_No                | -0.58 (Negativo)        | Clientes sin internet tienen menor propensión a rotar.    |
| Soporte_Tecnico                     | -0.40 (Negativo)        | Contratar soporte técnico reduce el Churn.                                                                 |
| Seguridad_Online                    | -0.37 (Negativo)        | Servicios de seguridad online reducen el Churn.                                                        |
| **Cargos_Totales** | +0.68 (Positivo)        | Mayor cargo total = mayor probabilidad de Churn. |
| **Servicio_Internet_Fiber optic** | +0.57 (Positivo)        | Clientes con fibra óptica tienen mayor riesgo de Churn. |
| Facturacion_Electronica             | +0.38 (Positivo)        | Facturación electrónica asociada a mayor rotación.                                        |

---

## 💡 Recomendaciones Estratégicas

1. **Retención temprana:** Programas de bienvenida y seguimiento en los primeros 3–6 meses.  
2. **Contratos de largo plazo:** Incentivar migración a planes de 1 o 2 años.  
3. **Optimizar fibra óptica:** Analizar experiencia del cliente, soporte y precios.  
4. **Revisar estrategias de precios:** Ajustar planes para clientes con altos cargos acumulados.  
5. **Servicios de valor agregado:** Fomentar soporte técnico y seguridad online.  
6. **Sistema de alertas:** Implementar alertas automáticas usando el modelo para intervenciones proactivas.  

---

## 🛠️ Tecnologías utilizadas
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook
