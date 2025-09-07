1. Análisis preliminar del problema

a. Determine si se trata de un problema de clasificación o regresión.

El target de la base de datos escogida es TenYearCHD, este valor está comprendido entre 0 y 1, por lo que este dataset nos presenta un problema de clasificación binario.

b. Clasifique las características en tipos de variables (numéricas, categóricas, binarias, ordinales, etc.).

las variables de mi dataset son: "age", "cigsPerDay", "education", "totChol", "sysBP", "diaBP", "BMI", "heartRate", "glucose", "male", "currentSmoker", "BPMeds", "prevalentStroke", "prevalentHyp", "diabetes" y "TenYearCHD" y todas son de tipo numérico (int o float, según la función .info()) Aunque durante el desarrollo del código separé variables como numéricas y binarias, realmente todas son numéricas, solo que algunas solo tienen 2 valores, por lo que no eran necesarias para la estandarización.

c. Investigue y explique el protocolo de adquisición y/o generación de datos que siguieron los investigadores.

El dataset Framingham proviene del Framingham Heart Study, un estudio epidemiológico muy conocido en medicina preventiva y cardiología que comenzó en 1948 en la ciudad de Framingham, Massachusetts (EE. UU.), con unos 5.200 hombres y mujeres de entre 30 y 62 años que no tenían enfermedad cardiovascular al inicio.

-Exámenes médicos periódicos: a los participantes se les hicieron chequeos regulares cada 2–4 años, incluyendo:

* Medición de presión arterial (sistólica y diastólica).
* Peso y altura (para calcular el índice de masa corporal).
* Colesterol total en sangre.
* Glucosa en sangre.
* Frecuencia cardiaca.
* Hábitos como fumar o no, cantidad de cigarrillos, consumo de medicamentos, etc.

-Seguimiento a largo plazo: se observó a los pacientes durante muchos años para registrar si desarrollaban enfermedades como hipertensión, diabetes, accidentes cerebrovasculares, y en particular enfermedad coronaria a 10 años (TenYearCHD), que es la variable objetivo del dataset.

-Expansión de cohortes: con el tiempo, se incluyeron descendientes de los primeros participantes y nuevas cohortes para aumentar el número de datos y diversidad poblacional.

-Construcción del dataset: los datos del CSV corresponden a una de las muestras derivadas de ese seguimiento, donde cada fila representa un individuo y cada columna un factor de riesgo o característica clínica.

2. Análisis exploratorio de datos (EDA)

Realice un EDA completo sobre el dataset:

-Distribuciones de las variables.

* male: variable binaria (0 = mujer, 1 = hombre). La distribución muestra que hay más mujeres que hombres en el dataset.

* age: distribución bastante uniforme entre 30 y 70 años, aunque se ve mayor concentración en los grupos de 40 a 60 años. Esto indica que el estudio se centró en población adulta de mediana edad.

* currentSmoker: binaria. Se observa que hay muchos fumadores en comparación con los no fumadores, lo cual es un factor de riesgo importante para enfermedad cardiovascular.

* cigsPerDay: la mayoría fuma 0 cigarrillos, y hay pequeños grupos en valores específicos (10, 20, 30). Esto sugiere que quienes fuman lo hacen con frecuencias típicas (media cajetilla, una cajetilla, etc.).

* prevalentStroke: binaria, con casi todos los valores en 0. Esto muestra que muy pocos pacientes tuvieron un accidente cerebrovascular previo.

* prevalentHyp: binaria, con más personas sin hipertensión que con hipertensión, aunque sí hay una proporción relevante de hipertensos.

* diabetes: binaria, con la gran mayoría en 0. Esto indica que la diabetes no es tan frecuente en la muestra, pero sí aparece en un grupo reducido.

* totChol (colesterol total): distribución sesgada a la derecha (la mayoría entre 150 y 300 mg/dL). Pocos valores extremos altos.

* sysBP (presión sistólica): distribución con sesgo a la derecha. La mayoría está entre 110 y 150 mmHg, pero algunos pacientes alcanzan hasta 250 mmHg, lo que refleja hipertensión severa en casos puntuales.

* diaBP (presión diastólica): distribución normal centrada cerca de 80 mmHg, con pocos valores muy altos.

* BMI (índice de masa corporal): distribución cercana a normal, centrada entre 25 y 30. Esto indica que la mayoría de pacientes tienen sobrepeso u obesidad ligera.

* heartRate (frecuencia cardíaca): distribución aproximadamente normal, centrada alrededor de 75 lpm. Existen algunos valores extremos bajos y altos.

* glucose: mayoría alrededor de 70–100 mg/dL, pero se observan valores extremos altos (>200 mg/dL), probablemente pacientes diabéticos no controlados.

* TenYearCHD (variable objetivo: riesgo de enfermedad coronaria a 10 años): binaria, con más valores en 0 (sin evento) que en 1 (con evento). Esto indica desbalance de clases (casos positivos son mucho menores).

- Correlaciones entre variables.

 Matriz de correlación (heatmap)

Se observan correlaciones fuertes/claras entre pares de variables clínicas: por ejemplo sysBP ↔ diaBP (alta correlación positiva), y currentSmoker ↔ cigsPerDay (esperable: los que fuman tienden a más cig/día). También se notan relaciones entre prevalentHyp, sysBP y diaBP (hipertensión relacionada con mayor presión arterial medida). La correlación directa entre varias variables y TenYearCHD no es extremadamente alta en la mayoría de los casos: las variables más asociadas visualmente con TenYearCHD son age, sysBP, prevalentHyp, diaBP y glucose (relación positiva).

 Boxplots por variable vs TenYearCHD (distribuciones por clase)

* Age: La edad es un predictor fuerte (riesgo aumenta con la edad).

* cigsPerDay: fumar importa, pero la variable no es simétrica ni lineal. currentSmoker y cigsPerDay capturan distinto aspecto (binaria vs cantidad).

* totChol: colesterol tiene algunos pacientes con valores extremos; la relación con CHD aquí parece débil/moderada.

* sysBP: alta presión sistólica está asociada a mayor riesgo — es un predictor importante.

* diaBP: similar a sysBP

* BMI: BMI tiene efecto, pero débil en este dataset.

* heartRate: poco informativa sola.

* glucose: hiper-glicemia/diabetes está asociada con riesgo (coincide con correlación con diabetes).

- Relación entre variables predictoras y el target.

* Variables con mayor correlación positiva.

Edad (age): Es la variable con mayor peso (≈ 0.22). Cuanto más edad tiene una persona, mayor es la probabilidad de presentar enfermedad coronaria. Esto tiene mucho sentido clínico, porque la edad es uno de los factores de riesgo más fuertes.

Presión arterial sistólica (sysBP): Correlación alta, segunda en importancia (≈ 0.20). Una presión sistólica elevada aumenta directamente el riesgo cardiovascular (daño vascular, hipertrofia cardíaca, aterosclerosis).

Hipertensión prevalente (prevalentHyp): También con peso considerable (≈ 0.16). Tener diagnóstico de hipertensión previa es un fuerte predictor, lo que refuerza el papel de la presión arterial en el riesgo.

Presión arterial diastólica (diaBP): Correlación positiva moderada (≈ 0.13). Complementa a la presión sistólica: ambas reflejan carga hemodinámica sobre el corazón y los vasos.

Glucosa (glucose): Correlación moderada (≈ 0.12). La hiperglucemia está vinculada con daño endotelial y aterosclerosis, además de que suele reflejar riesgo de diabetes.

Diabetes: Correlación similar a glucosa (≈ 0.10). El diagnóstico de diabetes es reconocido como uno de los principales factores de riesgo cardiovascular.

* Variables con correlación positiva baja

Sexo masculino (male): Ligera correlación (≈ 0.09). Es bien sabido que los hombres tienen mayor riesgo coronario que las mujeres antes de la menopausia.

Tratamiento con fármacos para la presión (BPMeds): Correlación baja (≈ 0.09). Tener medicación antihipertensiva puede indicar que el paciente ya tenía presión alta, aunque también implica cierto control.

Colesterol total (totChol): Correlación baja (≈ 0.08). El colesterol es un factor clásico, pero en este dataset no parece tan determinante como la presión arterial o la edad.

* Variables con correlación muy baja

Índice de masa corporal (BMI): Correlación muy baja (≈ 0.07). Aunque el sobrepeso/obesidad es factor de riesgo, aquí su efecto parece diluido frente a otras variables más directas.

Accidente cerebrovascular previo (prevalentStroke): Correlación baja (≈ 0.06). Tener un ACV previo puede relacionarse con enfermedad vascular general, pero no es el predictor más fuerte de CHD en este dataset.

Número de cigarrillos por día (cigsPerDay): Correlación débil (≈ 0.06). Aunque el tabaquismo es factor de riesgo, aquí la variable no pesa tanto porque hay otros predictores más directos.

Frecuencia cardíaca (heartRate): Correlación muy baja (≈ 0.02). Puede reflejar cierto estado de salud cardiovascular, pero no es un predictor central.

Fumador actual (currentSmoker): Es la menor correlación de todas (≈ 0.02). Llama la atención, porque fumar sí es factor de riesgo, pero en este dataset no muestra un peso alto (quizás por la característica binaria de la clase, esta no tuvo mucho peso en las predicciones).

4. Responda.
- ¿Cuál modelo tuvo mejor desempeño?

En Test Accuracy, tanto Random Forest como la Deep Neural Net alcanzan 0.8475, siendo los de mejor desempeño. El kNN quedó ligeramente por debajo (0.8333).

- ¿Alguno presentó overfitting o underfitting? ¿Cómo lo detectó?

Random Forest: Tiene Train Accuracy = 1.0 (100%), pero Validation y Test bajan a ~0.84. Esto indica overfitting, ya que memorizó el entrenamiento y perdió capacidad de generalización.

kNN: Train, Val y Test están cercanos (~0.86 → 0.83). No hay una gran brecha, pero las tres métricas son más bajas → leve underfitting, porque no alcanza el mismo nivel de desempeño que los otros modelos.

Deep Neural Net: Train (0.848), Val (0.844) y Test (0.847) están muy cercanos. Buen balance, no hay overfitting ni underfitting significativo.

- ¿Cuál seleccionaría para producción y por qué?

Seleccionaría la Deep Neural Net, porque tiene un desempeño equivalente al Random Forest en validación y prueba pero generaliza mejor, ya que no muestra síntomas de overfitting. Es más robusta y confiable en entornos de producción.

5. Prueba con muestra artificial

- ¿El resultado tiene sentido?

sí. Aunque el paciente presenta factores de riesgo (edad, hipertensión, sobrepeso, tabaquismo), la probabilidad es moderada (42%), no extremadamente alta. Esto refleja que hay riesgo, pero no lo suficiente para que el modelo lo clasifique como positivo (se necesita > 50% para que prediga “1”).
Es consistente: no es bajo riesgo total, pero tampoco crítico.

- ¿Qué pasaría si modificara una o más variables de la muestra?

Si aumentas factores de riesgo (ej. más edad, colesterol más alto, glucosa en rango de diabetes, fumar más cigarrillos), la probabilidad de riesgo aumentaría y podría pasar de 0 → 1 (positivo).

Si reduces factores de riesgo (ej. dejar de fumar, tener presión arterial normal, bajar IMC a rango saludable, glucosa normal), la probabilidad bajaría por debajo de 0.42, reforzando la predicción de bajo riesgo.

6. Investigue y explique las siguientes estrategias:

-K-Fold Cross Validation.

Divide el dataset en K particiones (folds) del mismo tamaño. Se entrena el modelo K veces, cada vez usando un fold distinto como conjunto de validación y los demás como entrenamiento. El resultado final es el promedio de las métricas de las K ejecuciones.L a ventaja es que usa todo el dataset tanto para entrenar como para validar, lo que da una estimación más estable del desempeño.

-Leave-One-Out Cross Validation (LOOCV).

Es un caso extremo de K-Fold donde K = número de muestras. Se entrena el modelo tantas veces como registros haya, dejando siempre 1 muestra como validación y usando el resto para entrenamiento. El promedio de todos los entrenamientos da la métrica final. La ventaja de este es que usa el máximo posible de datos en cada entrenamiento. Pero tiene una desventaja y es que es muy costoso computacionalmente en datasets grandes.

- ¿Son aplicables estas estrategias al dataset elegido?

Sí, pero con matices, el dataset Framingham tiene ~4200 registros después de limpiar datos. K-Fold CV es totalmente aplicable (ej. K=5 o K=10), porque permite evaluar de forma más confiable los modelos como kNN, Random Forest o DNN sin depender de un solo train/val/test split. LOOCV es teóricamente aplicable, pero poco práctico. Con más de 4000 muestras significaría entrenar el modelo 4000 veces → muy lento, sobre todo con la red neuronal.

- ¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?

Menos dependencia de una sola partición. En este código se usó un split fijo (70/15/15). Si la división saliera “desbalanceada” (ej. más enfermos en train que en test), el resultado puede estar sesgado. Con K-Fold se reduce ese riesgo porque todas las muestras pasan por entrenamiento y validación.

