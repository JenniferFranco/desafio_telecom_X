# README — Informe final: Análisis de Churn (TelecomX LATAM)

## Descripción
Este README acompaña al notebook `TelecomX_LATAM.ipynb` y contiene un resumen claro del trabajo realizado para analizar la evasión de clientes (Churn) en TelecomX LATAM.

---

## Estructura del notebook
1. **Librerías**: Importación de pandas, numpy, matplotlib, seaborn, scikit-learn, etc.
2. **Carga de datos**: Lectura del dataset y exploración inicial.
3. **Limpieza y preprocesamiento**: Manejo de valores faltantes, ajuste de tipos de datos, eliminación de duplicados y codificación de variables.
4. **Análisis Exploratorio de Datos (EDA)**: Estadísticas, tablas y visualizaciones para identificar patrones asociados al Churn.
5. **Conclusiones y recomendaciones**: Hallazgos clave y propuestas estratégicas.

---

## 🔹 Introducción
El objetivo principal fue identificar los factores que impulsan la evasión de clientes para diseñar estrategias que reduzcan el Churn. La pérdida de clientes impacta directamente la rentabilidad, por lo que este análisis es crítico para la sostenibilidad de la empresa.

---

## 🔹 Limpieza y Tratamiento de Datos
- Extracción de datos desde un archivo JSON alojado en una URL.
- Normalización del DataFrame para convertir columnas anidadas en columnas planas.
- Identificación y tratamiento de valores vacíos en `Charges.Total` y `Churn`.
- Eliminación de filas con datos faltantes críticos.
- Conversión de `Charges.Total` a formato numérico.

---

## 🔹 Análisis Exploratorio de Datos
- **Servicio y Contrato**: Los clientes con fibra óptica y contratos mes a mes tienen mayor tasa de Churn.
- **Demografía**: Mayor riesgo en clientes de la tercera edad y sin pareja ni dependientes.
- **Métodos de pago**: El cheque electrónico presenta mayor asociación con la evasión.
- **Facturación**: La facturación electrónica tiene más Churn que la física.
- **Antigüedad y Costos**: Los clientes con menor antigüedad y cargos mensuales altos (pero cargos totales bajos) muestran más probabilidad de baja.
- **Servicios adicionales**: Falta de seguridad en línea, respaldo, protección de dispositivos y soporte técnico aumenta el riesgo de Churn.

---

## 🔹 Conclusiones e Insights
El perfil más vulnerable:
- Nuevos clientes con contratos mes a mes.
- Usuarios de fibra óptica.
- Pagadores mediante cheque electrónico.
- Sin servicios adicionales.
- Segmento de tercera edad.

---

## 🔹 Recomendaciones
1. **Retención de nuevos clientes**: Seguimiento proactivo y beneficios para migrar a contratos de mayor duración.
2. **Mejora en fibra óptica**: Revisar calidad e incluir soporte y seguridad en línea.
3. **Incentivos para métodos de pago estables**: Beneficios para migrar a débito automático.
4. **Programas para tercera edad**: Paquetes adaptados con soporte accesible y facturación clara.

---
## Archivos adjuntos y dependencias
- `TelecomX_LATAM.ipynb` — Notebook principal.
## Archivos adjuntos y dependencias
- `TelecomX_LATAM (2).ipynb` — Notebook principal.
- (Opcional) `requirements.txt` — Lista de dependencias.
