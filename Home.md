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

TenYearCHD (variable objetivo: riesgo de enfermedad coronaria a 10 años): binaria, con más valores en 0 (sin evento) que en 1 (con evento). Esto indica desbalance de clases (casos positivos son mucho menores).
• Estadísticos descriptivos.
• Correlaciones entre variables.
• Relación entre variables predictoras y el target.
