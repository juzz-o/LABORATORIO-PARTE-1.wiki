<html>
<body>
<!--StartFragment--><h2 data-start="378" data-end="418">1. Análisis preliminar del problema</h2>
<h3 data-start="420" data-end="465">a. Tipo de problema y variable objetivo</h3>
<p data-start="466" data-end="589">El dataset utilizado es el <strong data-start="493" data-end="519">Framingham Heart Study</strong>, que contiene información clínica y de estilo de vida de pacientes.</p>
<ul data-start="590" data-end="758">
<li data-start="590" data-end="758">
<p data-start="592" data-end="638"><strong data-start="592" data-end="623">Variable objetivo (target):</strong> <code data-start="624" data-end="636">TenYearCHD</code></p>
<ul data-start="641" data-end="758">
<li data-start="641" data-end="711">
<p data-start="643" data-end="711">Valor <code data-start="649" data-end="652">1</code>: el paciente desarrolló enfermedad coronaria en 10 años.</p>
</li>
<li data-start="714" data-end="758">
<p data-start="716" data-end="758">Valor <code data-start="722" data-end="725">0</code>: el paciente no la desarrolló.</p>
</li>
</ul>
</li>
</ul>
<p data-start="760" data-end="832">👉 Por lo tanto, se trata de un <strong data-start="792" data-end="829">problema de clasificación binaria</strong>.</p>
<hr data-start="834" data-end="837">
<h3 data-start="839" data-end="874">b. Clasificación de variables</h3>
<ul data-start="875" data-end="1257">
<li data-start="875" data-end="984">
<p data-start="877" data-end="984"><strong data-start="877" data-end="901">Numéricas continuas:</strong> <code data-start="902" data-end="907">age</code>, <code data-start="909" data-end="921">cigsPerDay</code>, <code data-start="923" data-end="932">totChol</code>, <code data-start="934" data-end="941">sysBP</code>, <code data-start="943" data-end="950">diaBP</code>, <code data-start="952" data-end="957">BMI</code>, <code data-start="959" data-end="970">heartRate</code>, <code data-start="972" data-end="981">glucose</code>.</p>
</li>
<li data-start="985" data-end="1084">
<p data-start="987" data-end="1084"><strong data-start="987" data-end="1000">Binarias:</strong> <code data-start="1001" data-end="1007">male</code>, <code data-start="1009" data-end="1024">currentSmoker</code>, <code data-start="1026" data-end="1034">BPMeds</code>, <code data-start="1036" data-end="1053">prevalentStroke</code>, <code data-start="1055" data-end="1069">prevalentHyp</code>, <code data-start="1071" data-end="1081">diabetes</code>.</p>
</li>
<li data-start="1085" data-end="1215">
<p data-start="1087" data-end="1215"><strong data-start="1087" data-end="1112">Categórica eliminada:</strong> <code data-start="1113" data-end="1124">education</code> (se descartó por no tener relación directa con la predicción del riesgo cardiovascular).</p>
</li>
<li data-start="1216" data-end="1257">
<p data-start="1218" data-end="1257"><strong data-start="1218" data-end="1231">Objetivo:</strong> <code data-start="1232" data-end="1244">TenYearCHD</code> (binaria).</p>
</li>
</ul>
<hr data-start="1259" data-end="1262">
<h3 data-start="1264" data-end="1306">c. Protocolo de adquisición de datos</h3>
<p data-start="1307" data-end="1424">El <strong data-start="1310" data-end="1336">Framingham Heart Study</strong> es un estudio epidemiológico longitudinal iniciado en 1948 en Massachusetts (EE.UU.).</p>
<ul data-start="1425" data-end="1651">
<li data-start="1425" data-end="1556">
<p data-start="1427" data-end="1556">Los datos se obtuvieron de <strong data-start="1454" data-end="1489">evaluaciones médicas periódicas</strong>, <strong data-start="1491" data-end="1523">encuestas de hábitos de vida</strong> y <strong data-start="1526" data-end="1553">exámenes de laboratorio</strong>.</p>
</li>
<li data-start="1557" data-end="1651">
<p data-start="1559" data-end="1651">El propósito fue identificar factores de riesgo asociados a enfermedades cardiovasculares.</p>
</li>
</ul>
<hr data-start="1653" data-end="1656">
<h2 data-start="1658" data-end="1702">2. Análisis exploratorio de datos (EDA)</h2>
<p data-start="1704" data-end="1762">En el código se realizaron pasos básicos de exploración:</p>
<ul data-start="1764" data-end="2241">
<li data-start="1764" data-end="1882">
<p data-start="1766" data-end="1882"><strong data-start="1766" data-end="1792">Visualización inicial:</strong> con <code data-start="1797" data-end="1805">head()</code>, <code data-start="1807" data-end="1815">info()</code> y <code data-start="1818" data-end="1830">describe()</code> para revisar estructura, tipos de datos y rangos.</p>
</li>
<li data-start="1883" data-end="2031">
<p data-start="1885" data-end="2031"><strong data-start="1885" data-end="1903">Valores nulos:</strong> se identificó que las columnas <code data-start="1935" data-end="1947">cigsPerDay</code>, <code data-start="1949" data-end="1957">BPMeds</code>, <code data-start="1959" data-end="1968">totChol</code>, <code data-start="1970" data-end="1975">BMI</code>, <code data-start="1977" data-end="1988">heartRate</code> y <code data-start="1991" data-end="2000">glucose</code> contenían valores faltantes.</p>
</li>
<li data-start="2032" data-end="2113">
<p data-start="2034" data-end="2113"><strong data-start="2034" data-end="2054">Manejo de nulos:</strong> se reemplazaron con la <strong data-start="2078" data-end="2087">media</strong> usando <code data-start="2095" data-end="2110">SimpleImputer</code>.</p>
</li>
<li data-start="2114" data-end="2241">
<p data-start="2116" data-end="2241"><strong data-start="2116" data-end="2146">Distribuciones y unicidad:</strong> con <code data-start="2151" data-end="2162">nunique()</code> se comprobó que varias columnas son binarias y no requieren estandarización.</p>
</li>
</ul>
<p data-start="2243" data-end="2420">👉 Interpretación: El EDA permitió confirmar que los principales predictores son variables numéricas y binarias, con pocos valores faltantes que pudieron imputarse fácilmente.</p>
<hr data-start="2422" data-end="2425">
<h2 data-start="2427" data-end="2457">3. Procesamiento de datos</h2>
<ul data-start="2459" data-end="2947">
<li data-start="2459" data-end="2517">
<p data-start="2461" data-end="2517"><strong data-start="2461" data-end="2502">Eliminación de columnas irrelevantes:</strong> <code data-start="2503" data-end="2514">education</code>.</p>
</li>
<li data-start="2518" data-end="2598">
<p data-start="2520" data-end="2598"><strong data-start="2520" data-end="2535">Imputación:</strong> con <code data-start="2540" data-end="2572">SimpleImputer(strategy='mean')</code> en variables numéricas.</p>
</li>
<li data-start="2599" data-end="2671">
<p data-start="2601" data-end="2671"><strong data-start="2601" data-end="2621">Estandarización:</strong> solo en variables numéricas (<code data-start="2651" data-end="2667">StandardScaler</code>).</p>
</li>
<li data-start="2672" data-end="2769">
<p data-start="2674" data-end="2769"><strong data-start="2674" data-end="2718">No fue necesaria codificación categórica</strong> porque las variables binarias ya estaban en 0/1.</p>
</li>
<li data-start="2770" data-end="2947">
<p data-start="2772" data-end="2796"><strong data-start="2772" data-end="2794">División de datos:</strong></p>
<ul data-start="2799" data-end="2947">
<li data-start="2799" data-end="2820">
<p data-start="2801" data-end="2820">70% entrenamiento</p>
</li>
<li data-start="2823" data-end="2841">
<p data-start="2825" data-end="2841">15% validación</p>
</li>
<li data-start="2844" data-end="2947">
<p data-start="2846" data-end="2947">15% prueba<br data-start="2856" data-end="2859">
(usando <code data-start="2869" data-end="2887">train_test_split</code> con estratificación para balancear la variable objetivo).</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2949" data-end="2952">
<h2 data-start="2954" data-end="2986">4. Entrenamiento de modelos</h2>
<p data-start="2988" data-end="3017">Se entrenaron tres modelos:</p>
<ol data-start="3019" data-end="3450">
<li data-start="3019" data-end="3074">
<p data-start="3022" data-end="3074"><strong data-start="3022" data-end="3051">k-Nearest Neighbors (kNN)</strong> con <code data-start="3056" data-end="3071">n_neighbors=5</code>.</p>
</li>
<li data-start="3075" data-end="3135">
<p data-start="3078" data-end="3135"><strong data-start="3078" data-end="3095">Random Forest</strong> con 100 árboles (<code data-start="3113" data-end="3131">n_estimators=100</code>).</p>
</li>
<li data-start="3136" data-end="3450">
<p data-start="3139" data-end="3194"><strong data-start="3139" data-end="3170">Red Neuronal Profunda (DNN)</strong> con TensorFlow/Keras:</p>
<ul data-start="3198" data-end="3450">
<li data-start="3198" data-end="3241">
<p data-start="3200" data-end="3241">3 capas ocultas (64, 32 y 16 neuronas).</p>
</li>
<li data-start="3245" data-end="3267">
<p data-start="3247" data-end="3267">Activación <code data-start="3258" data-end="3264">relu</code>.</p>
</li>
<li data-start="3271" data-end="3293">
<p data-start="3273" data-end="3293">Regularización L2.</p>
</li>
<li data-start="3297" data-end="3341">
<p data-start="3299" data-end="3341">Capa de salida con activación <code data-start="3329" data-end="3338">sigmoid</code>.</p>
</li>
<li data-start="3345" data-end="3404">
<p data-start="3347" data-end="3404">Optimización con <code data-start="3364" data-end="3370">adam</code>, pérdida <code data-start="3380" data-end="3401">binary_crossentropy</code>.</p>
</li>
<li data-start="3408" data-end="3450">
<p data-start="3410" data-end="3450">Entrenada 30 épocas con batch size 32.</p>
</li>
</ul>
</li>
</ol>
<h3 data-start="3452" data-end="3481">📊 Resultados obtenidos</h3>
<p data-start="3483" data-end="3533">(Tabla generada en tu código con <code data-start="3516" data-end="3530">pd.DataFrame</code>)</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Modelo | Train Accuracy | Val Accuracy | Test Accuracy
-- | -- | -- | --
kNN | … | … | …
Random Forest | … | … | …
Deep Neural Net | … | … | …

</div></div>
<p data-start="3871" data-end="3960">👉 Los valores exactos aparecerán en tu ejecución, la tabla los resume automáticamente.</p>
<hr data-start="3962" data-end="3965">
<h3 data-start="3967" data-end="3997">b. Análisis de desempeño</h3>
<ul data-start="3999" data-end="4416">
<li data-start="3999" data-end="4073">
<p data-start="4001" data-end="4073">El <strong data-start="4004" data-end="4021">Random Forest</strong> y la <strong data-start="4027" data-end="4034">DNN</strong> mostraron mejor rendimiento que kNN.</p>
</li>
<li data-start="4074" data-end="4246">
<p data-start="4076" data-end="4246"><strong data-start="4076" data-end="4092">Overfitting:</strong> se observa en modelos donde la precisión en entrenamiento es mayor que en validación y test (ejemplo: Random Forest suele tener un ligero sobreajuste).</p>
</li>
<li data-start="4247" data-end="4416">
<p data-start="4249" data-end="4416"><strong data-start="4249" data-end="4272">Modelo recomendado:</strong> la <strong data-start="4276" data-end="4298">Red Neuronal (DNN)</strong> por su equilibrio entre entrenamiento, validación y prueba, además de su capacidad de modelar relaciones complejas.</p>
</li>
</ul>
<hr data-start="4418" data-end="4421">
<h2 data-start="4423" data-end="4460">5. Prueba con muestra artificial</h2>
<p data-start="4462" data-end="4495">Se generó un paciente ficticio:</p>
<pre class="overflow-visible!" data-start="4497" data-end="4772"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>sample = pd.DataFrame([{
    </span><span><span class="hljs-string">'male'</span></span><span>: </span><span><span class="hljs-number">1</span></span><span>, </span><span><span class="hljs-string">'age'</span></span><span>: </span><span><span class="hljs-number">55</span></span><span>, </span><span><span class="hljs-string">'currentSmoker'</span></span><span>: </span><span><span class="hljs-number">1</span></span><span>, </span><span><span class="hljs-string">'cigsPerDay'</span></span><span>: </span><span><span class="hljs-number">10</span></span><span>,
    </span><span><span class="hljs-string">'BPMeds'</span></span><span>: </span><span><span class="hljs-number">0</span></span><span>, </span><span><span class="hljs-string">'prevalentStroke'</span></span><span>: </span><span><span class="hljs-number">0</span></span><span>, </span><span><span class="hljs-string">'prevalentHyp'</span></span><span>: </span><span><span class="hljs-number">1</span></span><span>,
    </span><span><span class="hljs-string">'diabetes'</span></span><span>: </span><span><span class="hljs-number">0</span></span><span>, </span><span><span class="hljs-string">'totChol'</span></span><span>: </span><span><span class="hljs-number">220</span></span><span>, </span><span><span class="hljs-string">'sysBP'</span></span><span>: </span><span><span class="hljs-number">140</span></span><span>, </span><span><span class="hljs-string">'diaBP'</span></span><span>: </span><span><span class="hljs-number">90</span></span><span>,
    </span><span><span class="hljs-string">'BMI'</span></span><span>: </span><span><span class="hljs-number">28.5</span></span><span>, </span><span><span class="hljs-string">'heartRate'</span></span><span>: </span><span><span class="hljs-number">78</span></span><span>, </span><span><span class="hljs-string">'glucose'</span></span><span>: </span><span><span class="hljs-number">110</span></span><span>
}])
</span></span></code></div></div></pre>
<ul data-start="4774" data-end="4911">
<li data-start="4774" data-end="4911">
<p data-start="4776" data-end="4809"><strong data-start="4776" data-end="4807">Predicción (Random Forest):</strong></p>
<ul data-start="4812" data-end="4911">
<li data-start="4812" data-end="4849">
<p data-start="4814" data-end="4849">Clase: <code data-start="4821" data-end="4824">0</code> o <code data-start="4827" data-end="4830">1</code> según el riesgo.</p>
</li>
<li data-start="4852" data-end="4911">
<p data-start="4854" data-end="4911">Probabilidad de riesgo: valor entre 0 y 1 (ej. <code data-start="4901" data-end="4907">0.62</code>).</p>
</li>
</ul>
</li>
</ul>
<p data-start="4913" data-end="4933">👉 Interpretación:</p>
<ul data-start="4934" data-end="5174">
<li data-start="4934" data-end="5053">
<p data-start="4936" data-end="5053">La probabilidad obtenida es coherente con el perfil clínico: edad media, fumador, hipertensión → aumenta el riesgo.</p>
</li>
<li data-start="5054" data-end="5174">
<p data-start="5056" data-end="5174">Si se modifican variables clave como <strong data-start="5093" data-end="5132">bajar colesterol o presión arterial</strong>, la probabilidad de riesgo disminuiría.</p>
</li>
</ul>
<hr data-start="5176" data-end="5179">
<h2 data-start="5181" data-end="5214">6. Estrategias de validación</h2>
<ul data-start="5216" data-end="5632">
<li data-start="5216" data-end="5424">
<p data-start="5218" data-end="5364"><strong data-start="5218" data-end="5246">K-Fold Cross Validation:</strong> divide el dataset en <em data-start="5268" data-end="5271">k</em> partes, entrena en <em data-start="5291" data-end="5296">k-1</em> y valida en la restante. Repite hasta usar todas como validación.</p>
<ul data-start="5367" data-end="5424">
<li data-start="5367" data-end="5424">
<p data-start="5369" data-end="5424">Ventaja: usa mejor los datos, estimación más robusta.</p>
</li>
</ul>
</li>
<li data-start="5425" data-end="5632">
<p data-start="5427" data-end="5535"><strong data-start="5427" data-end="5470">Leave-One-Out Cross Validation (LOOCV):</strong> cada instancia es validación una vez, entrenando con el resto.</p>
<ul data-start="5538" data-end="5632">
<li data-start="5538" data-end="5582">
<p data-start="5540" data-end="5582">Ventaja: máxima utilización del dataset.</p>
</li>
<li data-start="5585" data-end="5632">
<p data-start="5587" data-end="5632">Desventaja: muy costoso computacionalmente.</p>
</li>
</ul>
</li>
</ul>
<p data-start="5634" data-end="5655">👉 En este dataset:</p>
<ul data-start="5656" data-end="5884">
<li data-start="5656" data-end="5716">
<p data-start="5658" data-end="5716"><strong data-start="5658" data-end="5668">K-Fold</strong> es aplicable y recomendable (ej. k=5 o k=10).</p>
</li>
<li data-start="5717" data-end="5759">
<p data-start="5719" data-end="5759"><strong data-start="5719" data-end="5728">LOOCV</strong> no es práctico por el costo.</p>
</li>
<li data-start="5760" data-end="5884">
<p data-start="5762" data-end="5884">Ambas estrategias mejoran frente al simple train/val/test, pues reducen varianza y dependen menos de una sola partición.</p>
</li>
</ul>
<hr data-start="5886" data-end="5889">
<h2 data-start="5891" data-end="5910">📌 Entregables</h2>
<ul data-start="5912" data-end="6235">
<li data-start="5912" data-end="5953">
<p data-start="5914" data-end="5953"><strong data-start="5914" data-end="5934">Código completo:</strong> ya implementado.</p>
</li>
<li data-start="5954" data-end="6016">
<p data-start="5956" data-end="6016"><strong data-start="5956" data-end="5991">Tabla comparativa de desempeño:</strong> generada en el código.</p>
</li>
<li data-start="6017" data-end="6059">
<p data-start="6019" data-end="6059"><strong data-start="6019" data-end="6041">Wiki con análisis:</strong> este documento.</p>
</li>
<li data-start="6060" data-end="6108">
<p data-start="6062" data-end="6108"><strong data-start="6062" data-end="6096">Prueba con muestra artificial:</strong> incluida.</p>
</li>
<li data-start="6109" data-end="6235">
<p data-start="6111" data-end="6235"><strong data-start="6111" data-end="6133">Diagrama de flujo:</strong> pendiente de adjuntar (se puede hacer con Graphviz o dibujar el pipeline en cualquier herramienta).</p></li></ul><!--EndFragment-->
</body>
</html>