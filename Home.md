1. Análisis preliminar del problema

a. Determine si se trata de un problema de clasificación o regresión.

El target de la base de datos escogida es TenYearCHD, este valor está comprendido entre 0 y 1, por lo que este dataset nos presenta un problema de clasificación binario.

b. Clasifique las características en tipos de variables (numéricas,
categóricas, binarias, ordinales, etc.).

las variables de mi dataset son: "age", "cigsPerDay", "education", "totChol", "sysBP", "diaBP", "BMI", "heartRate", "glucose", "male", "currentSmoker", "BPMeds", "prevalentStroke", "prevalentHyp", "diabetes" y "TenYearCHD" y todas son de tipo numérico (int o float, según la función .info()) Aunque durante el desarrollo del código separé variables como numéricas y binarias, realmente todas son numéricas, solo que algunas solo tienen 2 valores, por lo que no eran necesarias para la estandarización.

c. Investigue y explique el protocolo de adquisición y/o generación de
datos que siguieron los investigadores.
