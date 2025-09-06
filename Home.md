1. Análisis preliminar del problema
a. Tipo de problema y target

Es un problema de clasificación binaria, porque el target TenYearCHD solo puede ser 0 (no riesgo) o 1 (riesgo).
El target es la columna TenYearCHD.

b. Tipos de variables

Numéricas: age, cigsPerDay, totChol, sysBP, diaBP, BMI, heartRate, glucose.

Binarias: male, currentSmoker, BPMeds, prevalentStroke, prevalentHyp, diabetes.

Eliminada: education (no se usó porque no aporta relación directa con el riesgo).

c. Protocolo de adquisición

El dataset viene del Framingham Heart Study, un estudio clínico iniciado en 1948 en EE.UU. para identificar factores de riesgo cardiovascular. Los datos fueron recolectados mediante exámenes médicos y seguimiento a largo plazo.

2. Análisis exploratorio de datos (EDA)
Distribuciones

Las variables numéricas como edad, colesterol y presión arterial tienen distribuciones normales sesgadas. Algunas como cigsPerDay muestran muchos ceros.

Estadísticos descriptivos

Con df.describe() se obtuvieron medias, desviaciones y rangos. Sirve para ver la variabilidad de cada variable.

Correlaciones

Con df.corr() se observó que la presión arterial (sysBP, diaBP) y la edad tienen correlación positiva con TenYearCHD.

Relación con el target

Las personas con más edad, colesterol alto, presión elevada y que fuman tienen mayor probabilidad de riesgo (se comprobó con gráficos seaborn tipo barplot o histplot).

3. Procesamiento de datos
Valores nulos

Se reemplazaron con la media usando SimpleImputer(strategy="mean").

Codificación

No se aplicó porque todas las variables ya eran numéricas o binarias.

Normalización / estandarización

Se estandarizaron las variables numéricas con StandardScaler.
Las binarias quedaron igual.

Reducción de dimensionalidad

No fue necesaria porque el dataset tiene pocas columnas.

División de datos

Se hizo 70% train, 15% validación y 15% prueba.

4. Entrenamiento de modelos
Modelos entrenados

k-Nearest Neighbors (KNN).

Random Forest.

Red Neuronal Profunda (3 capas ocultas).

Comparación

Se creó un DataFrame con los resultados (accuracy):

results = pd.DataFrame({
    "Modelo": ["kNN", "Random Forest", "Deep Neural Net"],
    "Train Accuracy": [knn_train_acc, rf_train_acc, dnn_train_acc],
    "Val Accuracy": [knn_val_acc, rf_val_acc, dnn_val_acc],
    "Test Accuracy": [knn_test_acc, rf_test_acc, dnn_test_acc]
})
print(results)

Mejor modelo

El Random Forest tuvo mejor desempeño general.

Overfitting / Underfitting

El KNN mostró underfitting (mal en train y test).
La DNN tendió a sobreajustar un poco (alta en train, menor en test).
El Random Forest estuvo más balanceado.

Selección para producción

Se elegiría Random Forest, por buen equilibrio y facilidad de interpretar.

5. Prueba con muestra artificial
Individuo inventado

Se probó un hombre de 55 años, fumador, colesterol 220, presión 140/90, BMI 28.5, glucosa 110.

Resultado

Random Forest predijo riesgo positivo (1) con probabilidad ~0.64.

Interpretación

El resultado tiene sentido porque es un paciente con varios factores de riesgo.
Si cambiamos variables (ejemplo: edad 30, colesterol 180, no fumador), la probabilidad baja.

6. Estrategias de validación
K-Fold Cross Validation

Divide los datos en k partes y entrena el modelo k veces, cada vez usando un bloque diferente como validación.
Da una medida más robusta del desempeño.

Leave-One-Out Cross Validation (LOOCV)

Usa un solo dato como validación y el resto como entrenamiento, repite hasta usar todos los datos una vez.
Es muy preciso pero más lento.

Aplicabilidad

Sí se pueden aplicar al dataset Framingham.
Serían útiles porque el dataset no es muy grande y permiten mejor uso de los datos.

7. Diagrama de flujo (pipeline)

Estructura básica:

Dataset → Limpieza (nulos, drop column) → Separar variables → 
Estandarizar numéricas → Train/Val/Test Split → 
Entrenar modelos (KNN, RF, DNN) → Comparación → Modelo final (RF) → 
Prueba con muestra artificial → Conclusiones