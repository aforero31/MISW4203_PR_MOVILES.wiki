# Resultado pruebas automatizadas y reconocimiento

* [Pruebas automatizadas](#Pruebas-automatizadas)
* [Pruebas reconocimiento Pixel 5 API 30](#Pruebas-reconocimiento-Pixel-5-API-30)
* [Pruebas reconocimiento Nexus 5 API 23](#Pruebas-reconocimiento-Nexus-5-API-23)

## Pruebas automatizadas

Se realiza la construcción de los scripts para ejecutar en Espresso, sin embargo, se observa errores en la ejecución de los mismos.

<img width="1120" alt="PruebasEspresso" src="https://user-images.githubusercontent.com/98658496/202935355-c1c089d0-3467-4b76-98c2-278e2d7ea313.png">

## Pruebas reconocimiento Pixel 5 API 30

Se procede de la misma forma a implementar pruebas de reconocimiento desde al funcionalidad de Firebase, la cual se observan los siguientes resultados: 

La aplicación generó una prueba de reconocimiento con un tiempo de duración de 1m 58 seg. El sistema identifica un total de 40 acciones para 1 actividad y 9 pantallas. 

<img width="505" alt="RastreoPixel5" src="https://user-images.githubusercontent.com/98658496/202934789-9bcb8ece-8fcc-4164-9b9f-a561dcbac1d9.png">

### Gráfico de rastreo originado

![web-build_20221120_s205_redfin-30-en_US-portrait_artifacts_output_sitemap](https://user-images.githubusercontent.com/98658496/202934957-44728806-34ed-4f20-bd8e-e6e0c25db77d.png)

### Resultado del reconocimiento

https://user-images.githubusercontent.com/98658496/202935237-e5334715-710a-49ee-a963-fa3641072ae3.mp4

## Pruebas reconocimiento Nexus 5 API 23

Esta prueba de reconocimiento no se completó en su totalidad. La aplicación cerró de manera inesperada al tratar de hacer la consulta del detalle de los coleccionistas. En este caso, como es el flujo que primero de ejecutó, la prueba no identificó los demás elementos que componen la App. En este caso se identificó solo 5 acciones para 1 actividad con 3 pantallas. 


### Grafico de rastreo

![mapaNexus5](https://user-images.githubusercontent.com/98658496/202936718-41c8be43-ce7e-42f7-bb18-65767553b7da.png)

### Resultado reconocimiento

https://user-images.githubusercontent.com/98658496/202936795-28ffcb81-bb4e-4e0d-8bd9-755a0eb2ec11.mp4





