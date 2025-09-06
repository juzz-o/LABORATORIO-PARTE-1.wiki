1. Análisis preliminar del problema

a. Determine si se trata de un problema de clasificación o regresión.

El target de la base de datos escogida es TenYearCHD, este valor está comprendido entre 0 y 1, por lo que este dataset nos presenta un problema de clasificación binario.

b. Clasifique las características en tipos de variables (numéricas,
categóricas, binarias, ordinales, etc.).

las variables de mi dataset son: "age", "cigsPerDay", "education", "totChol", "sysBP", "diaBP", "BMI", "heartRate", "glucose", "male", "currentSmoker", "BPMeds", "prevalentStroke", "prevalentHyp", "diabetes" y "TenYearCHD" y todas son de tipo numérico (int o float, según la función .info()) Aunque durante el desarrollo del código separé variables como numéricas y binarias, realmente todas son numéricas, solo que algunas solo tienen 2 valores, por lo que no eran necesarias para la estandarización.

c. Investigue y explique el protocolo de adquisición y/o generación de
datos que siguieron los investigadores.
El dataset Framingham proviene del Framingham Heart Study, un estudio epidemiológico muy conocido en medicina preventiva y cardiología.

El protocolo de obtención de datos fue el siguiente (resumen sencillo):

Inicio del estudio: comenzó en 1948 en la ciudad de Framingham, Massachusetts (EE. UU.), con unos 5.200 hombres y mujeres de entre 30 y 62 años que no tenían enfermedad cardiovascular al inicio.

Exámenes médicos periódicos: a los participantes se les hicieron chequeos regulares cada 2–4 años, incluyendo:

Medición de presión arterial (sistólica y diastólica).

Peso y altura (para calcular el índice de masa corporal).

Colesterol total en sangre.

Glucosa en sangre.

Frecuencia cardiaca.

Hábitos como fumar o no, cantidad de cigarrillos, consumo de medicamentos, etc.

Seguimiento a largo plazo: se observó a los pacientes durante muchos años para registrar si desarrollaban enfermedades como hipertensión, diabetes, accidentes cerebrovasculares, y en particular enfermedad coronaria a 10 años (TenYearCHD), que es la variable objetivo del dataset.

Expansión de cohortes: con el tiempo, se incluyeron descendientes de los primeros participantes y nuevas cohortes para aumentar el número de datos y diversidad poblacional.

Construcción del dataset: los datos del CSV corresponden a una de las muestras derivadas de ese seguimiento, donde cada fila representa un individuo y cada columna un factor de riesgo o característica clínica.
