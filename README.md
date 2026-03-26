🛒 Retail Analytics: Pipeline de Big Data & ML con PySpark
Este proyecto implementa un ecosistema integral de Big Data para la empresa ficticia RetailMax. El objetivo principal es transformar grandes volúmenes de datos transaccionales en insights accionables y modelos predictivos escalables utilizando Apache Spark.

🚀 Resumen del Proyecto
Se desarrolló un pipeline que abarca desde la ingesta de datos en crudo hasta la puesta en marcha de un modelo de Machine Learning para la segmentación de clientes.

🛠️ Tecnologías y Herramientas
Lenguaje: Python (PySpark)

Procesamiento: Apache Spark (SQL, RDD, MLlib)

Almacenamiento: Formato Parquet (Optimización Columnar)

Entorno: Google Colab / Entorno Distribuido

📈 Etapas de la Implementación
1. Fundamentos y Arquitectura (Lección 1-2)
Definición de las 5V del Big Data para el caso RetailMax.

Configuración de SparkSession y SparkContext para procesamiento en clúster.

2. Procesamiento con RDDs (Lección 3)
Manipulación de datos mediante transformaciones (map, filter) y acciones.

Documentación del linaje de datos (DAG) para asegurar la tolerancia a fallos.

3. Spark SQL y DataFrames (Lección 4)
Conversión de RDDs a DataFrames con esquemas definidos (StructType).

Generación de métricas de negocio: análisis de ventas por categoría (Liderado por Electrónica).

Implementación de almacenamiento en Parquet para mejorar la velocidad de lectura/escritura.

4. Machine Learning Escalable (Lección 5)
Construcción de un pipeline con VectorAssembler y StringIndexer.

Entrenamiento de un modelo de Regresión Logística.

Resultado: Precisión (Accuracy) del 100.00% en la clasificación de transacciones de alto valor.

🌟 Mejoras de Ingeniería (Nivel Experto)
Para diferenciar este proyecto, se aplicaron las siguientes optimizaciones:

Persistencia en RAM: Uso de .cache() tras la limpieza de datos, logrando una reducción del 62% en el tiempo de ejecución de los modelos de ML.

Validación de Integridad: Filtros avanzados para asegurar que solo transacciones con montos positivos ingresen al modelo.

Desarrollado por: Gianina Jensen Guzmán
Certificación: Data Science Bootcamp (Alkemy)
