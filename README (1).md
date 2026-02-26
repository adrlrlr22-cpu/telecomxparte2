Telecom X - Análisis de Evasión de Clientes (Parte 2: Modelado Predictivo)

​🎯 Propósito del Proyecto
​Este proyecto es la segunda fase del análisis de la evasión de clientes (Churn) de la empresa Telecom X. El objetivo principal es construir y evaluar modelos de machine learning que sean capaces de predecir qué clientes tienen una alta probabilidad de cancelar sus servicios. Al identificar a los clientes en riesgo, la empresa puede implementar estrategias de retención proactivas, como ofertas personalizadas o intervenciones de servicio al cliente, para mitigar la pérdida.

​📂 Estructura del Proyecto
​La organización del proyecto se ha diseñado para ser clara y reproducible.
​README.md: El archivo que estás leyendo, con la descripción del proyecto, la metodología y las instrucciones de ejecución.
​df_limpo.csv: El conjunto de datos procesado en la fase de análisis exploratorio (EDA), que sirve como punto de partida para el modelado.
​notebook/: (Recomendado) Carpeta para almacenar el cuaderno de Google Colab (Proyecto_TelecomX_Parte2.ipynb) que contiene todo el código del análisis.

​visualizaciones/: (Opcional) Carpeta para almacenar los gráficos e imágenes generadas durante el análisis.

​⚙️ Proceso de Preparación de Datos
​Antes de entrenar cualquier modelo, se realizó un proceso de preparación exhaustivo para asegurar la calidad y el formato correcto de los datos.
​Clasificación de Variables: Las variables se separaron en numéricas (ej., customer.tenure, account.Charges.Monthly) y categóricas (ej., internet.InternetService, account.Contract). La variable Churn fue designada como la variable objetivo a predecir.
​Codificación (Encoding): Se aplicó One-Hot Encoding a todas las variables categóricas para convertirlas en un formato numérico binario (0 y 1), lo que las hace compatibles con los algoritmos de machine learning.

​Separación de Datos: El conjunto de datos se dividió en un 80% para entrenamiento y un 20% para prueba. Se utilizó el parámetro stratify en la división para mantener la misma proporción de clientes que cancelaron (Churn) en ambos conjuntos, lo cual es crucial debido al desbalance de clases.
​🤔 Justificaciones de las Decisiones de Modelado
​Manejo de Valores Faltantes: Se descubrió que el conjunto de datos contenía valores NaN que causaban errores durante el entrenamiento de la Regresión Logística. Para solucionarlo, se implementó un SimpleImputer dentro del pipeline del modelo, que se encarga de rellenar los valores faltantes con la media de la columna de manera consistente para los conjuntos de entrenamiento y prueba.

​Multicolinealidad: Se realizó un análisis del Factor de Inflación de Varianza (VIF) para identificar variables altamente correlacionadas. Este análisis mostró que la columna account.Charges.Total tenía una fuerte multicolinealidad con customer.tenure y account.Charges.Monthly. Por esta razón, se decidió eliminar account.Charges.Total del conjunto de datos para mejorar la estabilidad y la interpretabilidad del modelo de Regresión Logística.
​📊 Gráficos e Insights Clave (EDA)
​El análisis exploratorio de datos (EDA) proporcionó hallazgos cruciales que justifican la selección de variables:
​Antigüedad vs. Churn: Los boxplots mostraron que la mediana de la antigüedad de los clientes que cancelan es significativamente menor que la de los que se quedan, indicando que la evasión es principalmente un problema de clientes nuevos.

​Contrato vs. Churn: La matriz de correlación y los gráficos de barras revelaron que los clientes con contratos "Month-to-month" tienen una alta correlación positiva con el Churn, lo que los convierte en un grupo de alto riesgo.
​Servicio de Internet vs. Churn: El servicio de Fibra Óptica también mostró una fuerte asociación con el Churn.

​🤖 Modelos Predictivos y Metodología
​Se entrenaron dos modelos de clasificación para comparar su rendimiento:
​Regresión Logística: Un modelo lineal que se entrenó a través de un Pipeline que incluye un SimpleImputer y un StandardScaler para manejar NaNs y estandarizar los datos.

​Random Forest: Un modelo basado en árboles, conocido por su capacidad para capturar relaciones complejas, que se entrenó directamente sobre los datos codificados.
​Ambos modelos fueron evaluados con métricas como Exactitud, Precisión, Recall, F1-score y la Matriz de Confusión, con un enfoque especial en las métricas más relevantes para el problema de desbalance de clases (Recall y F1-score).