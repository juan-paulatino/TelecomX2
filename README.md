# Informe Final del Análisis de Evasión de Clientes (Churn)

## 1. Introducción

El presente informe tiene como objetivo analizar el problema de la evasión de clientes (Churn) en la empresa TelecomX. La evasión de clientes es un factor crítico que impacta directamente en los ingresos y el crecimiento de la empresa. Comprender los factores que influyen en la decisión de un cliente de abandonar el servicio es fundamental para implementar estrategias efectivas de retención.

El análisis se basa en el conjunto de datos proporcionado, que contiene información sobre los clientes, sus servicios telefónicos y de internet, y los detalles de su cuenta, incluyendo si han evadido o no.

## 2. Limpieza y Tratamiento de Datos

El proceso de análisis comenzó con la carga de los datos desde un archivo JSON. Los datos fueron importados y estructurados en un DataFrame de pandas.

Se realizó una verificación inicial de la calidad de los datos, incluyendo la búsqueda de valores ausentes y filas duplicadas. No se encontraron valores ausentes ni filas duplicadas en las columnas principales. Sin embargo, se identificaron inconsistencias en los valores de algunas columnas anidadas, como 'No phone service' y 'No internet service'.

Para abordar estas inconsistencias y facilitar el análisis, se procedió a:

Reemplazar 'No phone service' por 'No' en la columna 'MultipleLines' dentro de la estructura anidada de 'phone'.
Reemplazar 'No internet service' por 'No' en las columnas relacionadas con internet dentro de la estructura anidada de 'internet'.
Aplanar las columnas anidadas ('customer', 'phone', 'internet', 'account') para convertirlas en columnas individuales en el DataFrame principal.
Además, se creó una nueva columna llamada 'Cuentas_Diarias' calculando el cargo diario a partir del cargo mensual ('account_Charges.Monthly').

Durante el análisis de la distribución de la variable 'Churn', se identificó una categoría inconsistente representada por una cadena vacía (''). Esta inconsistencia fue manejada reemplazando las cadenas vacías por el valor 'Unknown' para una representación más clara de los datos.

Se observó que la columna account_Charges.Total se cargó como tipo object y requirió ser eliminada al no poder ser convertida a un tipo numérico de manera sencilla en las etapas iniciales.

## 3. Análisis Exploratorio de Datos

Se realizó un análisis descriptivo para comprender la distribución de las variables numéricas y categóricas.

Distribución de Churn: La visualización de la distribución de la variable 'Churn' mostró que la mayoría de los clientes no han evadido, pero existe un porcentaje significativo de clientes que sí lo han hecho, además de una pequeña proporción de clientes con estado de churn desconocido.
Recuento de Evasión por Variables Categóricas: Se analizó la distribución de la evasión a través de varias variables categóricas. Los hallazgos clave incluyeron:
Los clientes con contratos "Month-to-month" tienen una tasa de evasión significativamente más alta en comparación con aquellos con contratos de uno o dos años.
Los clientes que utilizan "Electronic check" como método de pago presentan una mayor propensión a la evasión.
Los clientes con servicios de internet de "Fiber optic" muestran una tasa de evasión superior a los que usan DSL o no tienen servicio de internet.
La ausencia de servicios adicionales como "Online Security", "Tech Support", "Online Backup", "Device Protection", "Streaming TV", y "Streaming Movies" parece estar asociada con tasas de evasión más altas.
Los clientes que no tienen pareja ('Partner') o dependientes ('Dependents') tienden a evadir más.
Los clientes que optan por la facturación electrónica ('PaperlessBilling') también muestran una tasa de evasión más alta.
No se observaron diferencias significativas en la tasa de evasión basadas en el género ('customer_gender') o si tienen servicio telefónico ('phone_PhoneService').
Análisis de Correlación: La matriz de correlación reveló las relaciones entre las variables numéricas y la variable de churn (convertida a numérica). Las variables con mayor correlación (positiva o negativa) con churn incluyeron:
customer_tenure (correlación negativa): A mayor tiempo de contrato, menor probabilidad de evasión.
account_Contract_Two year (correlación negativa): Los contratos de dos años están fuertemente asociados con la no evasión.
internet_InternetService_Fiber optic (correlación positiva): El servicio de fibra óptica está asociado con una mayor evasión.
account_PaymentMethod_Electronic check (correlación positiva): El pago por cheque electrónico está asociado con una mayor evasión.
account_Charges.Monthly y Cuentas_Diarias (correlación positiva): Mayores cargos mensuales/diarios están asociados con una mayor evasión.
Análisis Dirigido: Las visualizaciones (boxplots) confirmaron que los clientes que evaden tienden a tener un tiempo de contrato (tenure) menor y cargos mensuales (Monthly Charges) mayores en comparación con los que no evaden.

## 4. Preparación de Datos para Modelado

Para preparar los datos para el modelado, se realizaron los siguientes pasos:

Se eliminaron columnas irrelevantes como customerID y account_Charges.Total.
Se aplicó One-Hot Encoding a las variables categóricas para convertirlas a un formato numérico.
Se identificó un desbalance significativo en la variable objetivo 'Churn', con una minoría de clientes en la categoría 'Yes' y una pequeña proporción en 'Unknown'.
Se aplicó la técnica SMOTE para balancear las clases 'Yes' y 'No', excluyendo la categoría 'Unknown' del proceso de balanceo.
Los datos fueron divididos en conjuntos de entrenamiento y prueba (80/20) para la evaluación del modelo.

## 5. Creación y Evaluación de Modelos Predictivos

Se entrenaron y evaluaron dos modelos de clasificación: Regresión Logística y Random Forest, excluyendo la clase 'Unknown' del entrenamiento y la evaluación para centrarse en la predicción de churn (Yes/No).

### 5.1. Modelo de Regresión Logística

Exactitud: 82.0%
Informe de Clasificación: Precisión, Recall y F1-score de aproximadamente 82% para ambas clases ('No' y 'Yes').
Matriz de Confusión:
Verdaderos Negativos (No predicho como No): 844
Falsos Positivos (No predicho como Yes): 191
Falsos Negativos (Yes predicho como No): 182
Verdaderos Positivos (Yes predicho como Yes): 853

### 5.2. Modelo de Bosque Aleatorio (Random Forest)

Exactitud: 85.3%
Informe de Clasificación:
Clase 'No': Precision 0.87, Recall 0.83, F1-score 0.85
Clase 'Yes': Precision 0.84, Recall 0.88, F1-score 0.86
Matriz de Confusión:
Verdaderos Negativos (No predicho como No): 859
Falsos Positivos (No predicho como Yes): 176
Falsos Negativos (Yes predicho como No): 129
Verdaderos Positivos (Yes predicho como Yes): 906

### 5.3. Comparación y Análisis Crítico

El Modelo de Bosque Aleatorio mostró un mejor desempeño general en comparación con la Regresión Logística. Aunque ambos modelos tuvieron una buena exactitud, el Random Forest fue superior en la identificación de los clientes que realmente evadieron, como lo demuestra su mayor Recall para la clase 'Yes' (0.88 vs 0.82) y un menor número de Falsos Negativos (129 vs 182). Reducir los falsos negativos es crucial en la predicción de churn para poder intervenir y retener a los clientes en riesgo.

Ninguno de los modelos mostró signos claros de overfitting o underfitting en esta etapa, ya que las métricas en el conjunto de prueba son razonables y no hay una gran disparidad entre el rendimiento esperado y el observado.

## 6. Factores Clave que Influyen en la Cancelación

Basado en el análisis exploratorio y la evaluación de los modelos, los principales factores que influyen en la cancelación de clientes en TelecomX son:

Tipo de Contrato: Los contratos a corto plazo ('Month-to-month') son el predictor más fuerte de churn. Los clientes con contratos a largo plazo (uno o dos años) son significativamente menos propensos a evadir.
Método de Pago: El uso de 'Electronic check' está fuertemente asociado con una mayor tasa de evasión.
Servicio de Internet: Los clientes con servicio de 'Fiber optic' tienen una mayor propensión a evadir en comparación con aquellos con DSL o sin servicio de internet. La ausencia de servicios de seguridad y soporte en línea también incrementa el riesgo de churn.
Tiempo de Contrato (Tenure): Los clientes con menor antigüedad en la empresa son más propensos a evadir.
Cargos Mensuales/Diarios: Clientes con cargos mensuales/diarios más altos tienden a evadir más.
Características Demográficas/Servicios Adicionales: Clientes sin pareja o dependientes, y aquellos que optan por la facturación electrónica, también muestran una mayor tendencia a evadir.

## 7. Estrategias de Retención Propuestas

Basado en los factores identificados, se proponen las siguientes estrategias de retención:

Incentivos para Contratos a Largo Plazo: Implementar programas de descuento o beneficios exclusivos para motivar a los clientes actuales con contratos mes a mes a cambiarse a contratos de uno o dos años.
Promoción de Métodos de Pago Alternativos: Educar a los clientes sobre los beneficios de otros métodos de pago automáticos (transferencia bancaria, tarjeta de crédito) y ofrecer incentivos para cambiar de 'Electronic check'.
Mejorar la Experiencia del Cliente de Fibra Óptica: Investigar y resolver los problemas subyacentes que causan la mayor evasión en este segmento (por ejemplo, problemas técnicos, calidad de servicio). Ofrecer soporte técnico proactivo y soluciones rápidas.
Paquetes de Servicios de Valor Agregado: Promocionar la suscripción a servicios de seguridad en línea, soporte técnico y entretenimiento, destacando cómo estos servicios mejoran la experiencia y el valor del servicio de internet.
Programas de Fidelización Temprana: Implementar programas de retención dirigidos a clientes con bajo tiempo de contrato (tenure) para construir lealtad desde el principio.
Análisis de Clientes de Alto Gasto: Investigar las razones detrás de la mayor evasión en clientes con altos cargos mensuales. Podría ser necesario revisar los planes de precios o ofrecer opciones más flexibles.
Segmentación y Comunicación Personalizada: Utilizar el modelo predictivo para identificar a los clientes con alto riesgo de evasión y dirigirles ofertas de retención personalizadas, como descuentos, servicios adicionales gratuitos por un tiempo limitado, o contacto proactivo del servicio al cliente.

## 8. Conclusiones

El análisis ha proporcionado información valiosa sobre los impulsores clave de la evasión de clientes en TelecomX. El modelo de Bosque Aleatorio se identifica como el más adecuado para predecir la deserción. Las estrategias de retención propuestas, enfocadas en los factores de riesgo identificados, pueden ayudar a la empresa a reducir la tasa de abandono y mejorar la rentabilidad a largo plazo. Se recomienda implementar un sistema de monitoreo continuo para evaluar la efectividad de las estrategias de retención y refinar el modelo predictivo a medida que se disponga de nuevos datos.
