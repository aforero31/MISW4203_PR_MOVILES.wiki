## Test de accesibilidad

Se usó la herramenta "Test de accesibilidad" suministrada por google. Los resultados obtenidos son los siguientes

### Vista usuarios

<img src=https://user-images.githubusercontent.com/99229818/205459379-9cc2723b-0756-469d-a5ad-b58b642284b5.png alt="drawing" width="200"/>

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/my_toolbar - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Vista menú visitante

<img src=https://user-images.githubusercontent.com/99229818/205459569-c5479324-5986-44b9-bce2-d8292cb78709.png alt="drawing" width="200"/>

* Contraste de la imagen - [0,66][112,178] - La relación de contraste de la imagen es 2.66. Esta relación se basa en un color de primer plano estimado de #0D001F y un color de fondo estimado de #6200EE. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/my_toolbar - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Vista detalle coleccionista

<img src=https://user-images.githubusercontent.com/99229818/205459877-7211b213-6d6f-424a-a631-3ad106b1a3c9.png alt="drawing" width="200"/>

* Contraste de la imagen - [0,66][112,178] - La relación de contraste de la imagen es 2.66. Esta relación se basa en un color de primer plano estimado de #0D001F y un color de fondo estimado de #6200EE. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?

* Contraste de la imagen - com.example.moviles_vinils_app_grupo_32:id/imageView2 - La relación de contraste de la imagen es 1.36. Esta relación se basa en un color de primer plano estimado de #DDDDDD y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/my_toolbar - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Vista lista álbumes

<img src=https://user-images.githubusercontent.com/99229818/205459976-dbd176db-8154-4254-95ae-be3394aeea76.png alt="drawing" width="200"/>

* Contraste de la imagen - [0,66][112,178] - La relación de contraste de la imagen es 2.66. Esta relación se basa en un color de primer plano estimado de #0D001F y un color de fondo estimado de #6200EE. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?

Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/my_toolbar - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Vista creación de álbum
 
<img src=https://user-images.githubusercontent.com/99229818/205460040-3962477e-174b-4c2a-8335-425d1f5acec8.png alt="drawing" width="200"/>

* Contraste de la imagen - [0,66][112,178] - La relación de contraste de la imagen es 2.66. Esta relación se basa en un color de primer plano estimado de #0D001F y un color de fondo estimado de #6200EE. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/description - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/createAlbumBtn - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

* Ajuste de texto - com.example.moviles_vinils_app_grupo_32:id/my_toolbar - Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Solución de incidencias de accesibilidad

Para dar solución a las incidencias reportadas por la herramienta se realizarion los siguientes cambios

* Cambiar a light el panel superior para que el flechas de retroceso tuvieran el suficiente contraste.
* Hacer que la barra superior se dimensionara según el contenido y así permitir que el tamaño del texto pueda ser aumentado por el usuario.
* Cambiar la foto con poco contraste del coleccionista.

Se ejecutó nuevamente el análisis, que no arrojó sugerencias de accesibilidad en las pantallas

![WhatsApp Image 2022-12-03 at 6 23 10 PM](https://user-images.githubusercontent.com/99229818/205466521-cc240692-f893-4a4c-ae7d-03b48b7393b5.jpeg)

## Análisis con herramienta Lint

Para completar nuestro análisis de accesibilidad el equipo decidió usar la herramienta Lint proporcionada por el IDE Android Studio. Esta herramienta ejecuta un análisis estático de código, y una de sus actividades es el análisis de accesibilidad

Al ejecutar el análisis el resultado fue el siguiente

![image](https://user-images.githubusercontent.com/99229818/205460330-c0ca6bee-35ce-49f2-9f3b-3dbf39d5b986.png)

Se agregaron con el tag ```android:contentDescription``` la descripción de contenido sugerido por Lint. 

al ejecutar de nuevo el análisis evidenciamos que no hay hallazgos de accesibilidad.

![image](https://user-images.githubusercontent.com/99229818/205465646-9d7d65f8-a839-488d-8189-d1e69ef965a3.png)


