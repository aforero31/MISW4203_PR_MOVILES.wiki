# Análisis de desempeño

## Dispositivo: Pixel 5 API 30

Se realiza la prueba de reconocimiento desde Firebase con el fin de realizar un análisis general de la APK en un dispositivo externo a los empleados en la construcción de app, en este caso se toma el dispositivo por defecto: Pixel 5 API 30.

Se generó un test de reconocimiento con vídeo de 2 min. de duración en el cual se observa los siguientes resultados para el análisis de rendimiento que presenta la herramienta.

<img width="869" alt="api30_rendimiento" src="https://user-images.githubusercontent.com/98658496/202931099-faf47591-d7f7-48e5-b9f2-ca8ea3ed1b9b.png">

De acuerdo a lo anterior, se observa que el porcentaje de utilización de CPU presenta su mayor pico con un valor de 17,9% después que se solicita presentar la información detallada de un álbum. Por lo demás la curva se mantienen en un rango que se mantiene entre el 10 y 12%.

<img width="878" alt="RendimientoCPU" src="https://user-images.githubusercontent.com/98658496/202931536-cac775a2-48c8-4454-9d26-b36090a1117c.png">

Para el caso de la utilización de la memoria, se presenta su mayor utilización en la espera de visualizar el detalle del artista con un consumo de casi 180K. Para los demás eventos se mantiene constante entre los 120 y 160K.

<img width="1120" alt="RendimientoMemoria" src="https://user-images.githubusercontent.com/98658496/202931436-406f03e7-fd0a-4186-9f85-068bfd25ba2e.png">
