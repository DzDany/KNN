# K-Nearest Neighbors (KNN) Classifier

Este proyecto implementa un modelo de **K-Nearest Neighbors (KNN)** utilizando la librería `scikit-learn` para resolver tareas de **clasificación supervisada**.  
Se aplicó el algoritmo a los datasets **Iris** y **Spam**, comparando distintos valores de `k` mediante **validación cruzada** para seleccionar el modelo con mejor rendimiento.

---

## Descripción del proyecto

KNN (K-Nearest Neighbors) clasifica nuevas muestras basándose en la cercanía con sus vecinos más próximos en el espacio de características.  
En este proyecto se realizaron los siguientes pasos:

1. **Carga y preprocesamiento** de los datasets (Iris y Spam).
2. **División** en conjuntos de entrenamiento y prueba.
3. **Implementación** del modelo `KNeighborsClassifier` de `scikit-learn`.
4. **Validación cruzada** para evaluar diferentes valores de `k`.
5. **Selección del mejor modelo** según la métrica de precisión (*accuracy*).
6. **Evaluación final** del modelo seleccionado (matriz de confusión, precisión, recall y f1-score).

---

## Tecnologías utilizadas

- Python 🐍  
- scikit-learn  
- NumPy  
- Pandas  
