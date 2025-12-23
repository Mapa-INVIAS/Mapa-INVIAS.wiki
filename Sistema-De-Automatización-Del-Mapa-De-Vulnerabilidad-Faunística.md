# El sistema de automatización del mapa de vulnerabilidad

Se compone de una infraestructura segmentada en tres frentes de proceso, preprocesamiento, procesamiento y posprocesamiento. Cada uno, se forma elementos técnicos y tecnológicos que generan un cadena fluida y solido en cuanto a proceso, eficiencia y seguridad.
<img width="6584" height="300" alt="image" src="https://github.com/user-attachments/assets/606e9fe7-af17-4d32-9d31-d5b593204033" />

## Sistema de preprocesamiento:

El sistema de preprocesamiento se forma de una componente en la nube de **Google [Google Cloud Storage]** haciendo uso de un contenedor de almacenamiento (Bucket), donde se deposita la información extraída y procesada en Google Earth Engine (GEE). El sistema se compone en esencia de tres subsistemas.

- **Subsistema de generación de insumos**

> Esta función se comunica con el sistema de GEE, lanza la información (capas) y la almacena en el Bucket (CGS). La información se encuentra distribuida bajo la siguiente estructura.
> La primera capa corresponde al nombre de la capa, la segunda la fecha de proceso, la tercera el nombre de la región del INVIAS y la cuarta y última capa corresponde a las teselas que forman la región. Para esta versión se manejan tres capas **HANSEN**, **S2** y **SRTM**. Bajo está estructura el sistema brinda la facilidad para mantenerlo y escalarlo. También la estructura y las etiquetas aplicadas permiten monitorear tanto los tiempos de ejecución como la antigüedad que tiene cada una. Bajo este formato se facilita identificar con alta precisión la fecha en que se debe realizar la actualización de estas, manteniendo unos insumos actualizados. Estados favorables que al final brindan un mapa de vulnerabilidad faunística actualizado. Por otro lado al implementar funciones y motores auto activados, se mantiene un sistema de mínima intervención humana.
<img width="2960" height="600" alt="image" src="https://github.com/user-attachments/assets/90cbab00-73ec-4ebe-9d94-e17b904ba1ac" />

- **Subsistema de descarga de insumos**



- **Subsistema de generación de mosaico**

## Sistema de procesamiento:

## Sistema de posprocesamiento:

  