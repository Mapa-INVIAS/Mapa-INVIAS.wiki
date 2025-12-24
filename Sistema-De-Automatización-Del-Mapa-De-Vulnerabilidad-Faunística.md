# El sistema de automatización del mapa de vulnerabilidad

El sistema descrito se fundamenta en una infraestructura organizada en tres frentes principales: preprocesamiento, procesamiento y posprocesamiento. Esta segmentación permite que cada etapa cumpla una función específica dentro de la cadena de trabajo, garantizando que los datos o insumos pasen por un flujo ordenado y coherente. En el preprocesamiento se concentran las tareas iniciales de preparación, limpieza y adecuación de la información, lo que asegura que los elementos ingresen al núcleo del sistema en condiciones óptimas. El procesamiento, por su parte, constituye el corazón operativo, donde se aplican técnicas y tecnologías que transforman, analizan o producen resultados concretos con altos niveles de eficiencia. Finalmente, el posprocesamiento se encarga de la validación, almacenamiento y distribución de los productos generados, cerrando el ciclo con mecanismos que refuerzan la seguridad y la confiabilidad de todo el sistema.

La integración de estos tres frentes crea una cadena sólida y fluida que optimiza el rendimiento global. Cada componente técnico y tecnológico está diseñado para interactuar de manera armónica, evitando redundancias y potenciando la velocidad de respuesta. Además, la arquitectura segmentada no solo mejora la eficiencia, sino que también fortalece la seguridad, al permitir controles específicos en cada fase y reducir riesgos de fallos o vulnerabilidades. En conjunto, el sistema se convierte en una plataforma robusta que garantiza procesos estables, confiables y escalables, capaz de adaptarse a diferentes necesidades sin perder consistencia ni calidad en los resultados.

<!-- Se compone de una infraestructura segmentada en tres frentes de proceso, preprocesamiento, procesamiento y posprocesamiento. Cada uno, se forma elementos técnicos y tecnológicos que generan un cadena fluida y solido en cuanto a proceso, eficiencia y seguridad. -->
<img width="6584" height="280" alt="image" src="https://github.com/user-attachments/assets/606e9fe7-af17-4d32-9d31-d5b593204033" />

## Sistema de preprocesamiento:

El sistema de preprocesamiento se forma de una componente en la nube de **Google [Google Cloud Storage]** haciendo uso de un contenedor de almacenamiento (Bucket), donde se deposita la información extraída y procesada en Google Earth Engine (GEE). Este bloque se compone de tres subsistemas. 

- **Subsistema de generación de insumos**

> Esta función se comunica con el sistema de GEE, lanza la información (capas) y la almacena en el Bucket (CGS). La información se encuentra distribuida bajo la siguiente estructura.
> La primera capa corresponde al nombre de la capa, la segunda la fecha de proceso, la tercera el nombre de la región del INVIAS y la cuarta y última capa corresponde a las teselas que forman la región. Para esta versión se manejan tres capas **HANSEN**, **S2** y **SRTM**. Bajo está estructura el sistema brinda la facilidad para mantenerlo y escalarlo. También la estructura y las etiquetas aplicadas permiten monitorear tanto los tiempos de ejecución como la antigüedad que tiene cada una. Bajo este formato se facilita identificar con alta precisión la fecha en que se debe realizar la actualización de estas, manteniendo unos insumos actualizados. Estados favorables que al final brindan un mapa de vulnerabilidad faunística actualizado. Por otro lado al implementar funciones y motores auto activados, se mantiene un sistema de mínima intervención humana.
<p align="center">
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/90cbab00-73ec-4ebe-9d94-e17b904ba1ac" />
</p>

- **Subsistema de descarga de insumos**

> Esta función se comunica con el Bucket y extrae por medio de APIREST la información reciente almacenada en el contenedor. La función distribuye la carga direccionándola al sistema de almacenamiento del sistema de procesamiento. Al igual que en el contenedor, se mantiene el nombre de los directorios y la distribución del esquema.

- **Subsistema de generación de mosaico**

> Esta función agrupa todas las teselas en un solo bloque en toda Colombia por cada capa, en esta versión el resultado corresponde a tres capas.

La otra componente se forma de una serie de API's para esta versión se conectan a servidores como el Instituto de Hidrología, Meteorología y Estudios Ambientales IDEAM, el sistema de Parques Nacionales Naturales RUNAP y el Instituto Geográfico Agustín Codazzi IGAC. Tras extraer y descargar la información de parte de los servidores, la cadena continua con un proceso de rasterización de las capas y el cálculo de distancias euclidianas, cerrando con un proceso de alineación, tomando como referente las capas extraídas del Bucket de Google.

## Sistema de procesamiento:

El sistema de procesamiento se compone del modelo **MAXENT**. En este componente se concatena toda la información ya lista para ser consumida por el modelo. El sistema arroja 

## Sistema de posprocesamiento:

  