# Análisis de desempeño




## Dispositivo: Pixel 5 API 30

Se realiza la prueba de reconocimiento desde Firebase con el fin de realizar un análisis general de la APK en un dispositivo externo a los empleados en la construcción de app, en este caso se toma el dispositivo por defecto: Pixel 5 API 30.

Se generó un test de reconocimiento con vídeo de 2 min. de duración en el cual se observa los siguientes resultados para el análisis de rendimiento que presenta la herramienta.

<img width="869" alt="api30_rendimiento" src="https://user-images.githubusercontent.com/98658496/202931099-faf47591-d7f7-48e5-b9f2-ca8ea3ed1b9b.png">

De acuerdo a lo anterior, se observa que el porcentaje de utilización de CPU presenta su mayor pico con un valor de 17,9% después que se solicita presentar la información detallada de un álbum. Por lo demás la curva se mantienen en un rango que se mantiene entre el 10 y 12%.

<img width="878" alt="RendimientoCPU" src="https://user-images.githubusercontent.com/98658496/202931536-cac775a2-48c8-4454-9d26-b36090a1117c.png">

Para el caso de la utilización de la memoria, se presenta su mayor utilización en la espera de visualizar el detalle del artista con un consumo de casi 180K. Para los demás eventos se mantiene constante entre los 120 y 160K.

<img width="1120" alt="RendimientoMemoria" src="https://user-images.githubusercontent.com/98658496/202931436-406f03e7-fd0a-4186-9f85-068bfd25ba2e.png">

# Perfilamiento de App 

### Análisis de los datos obtenidos

* No se evidencia el impacto que tuvieron las micro-optimizaciones, se cree que puede deberse a la poca información que tiene la base de datos. La hipótesis es que, si hay una gran cantidad de datos los procesos mejorados podrían evidenciarse de mejor manera. Colocar el background en Null para algunas vistas no tuvo un efecto notorio en el desempeño
* Lint sugirió pocas optimizaciones para el performance, y las que se aplicaron suprimían variables que necesitaba la aplicación para funcionar, hay que ahondar en ciertos issues que requerían de mas experiencia para solucionarlos ya que Lint no mostraba una sugerencia de optimización.
* La implementación de coroutines tampoco tuvo un impacto importante en el desempeño, pero como en el primer punto creemos que se debe a la poca información que tiene la base de datos.

## Pixel 3a API 33

## Pruebas antes de micro-optimizaciones

### 1. Flujo de consulta de Álbumes y detalle de álbum

CPU

![CPUAlbumes](https://user-images.githubusercontent.com/99229818/202932643-51639bd8-ade3-46c6-846c-fea78d505d13.PNG)

Memoria

![MemoriaAlbumes2](https://user-images.githubusercontent.com/99229818/202932553-cde363c6-0ae4-4ba6-a953-6b249b27b44a.PNG)

Energía

![EnergyAlbumes](https://user-images.githubusercontent.com/99229818/202932555-3c00ecf4-9507-4cb3-ad24-65fdae416f4b.PNG)


### 2. Flujo de consulta de Artistas y detalle de artista


CPU

![image](https://user-images.githubusercontent.com/99229818/202932809-f590d375-29f0-4f17-8219-3d4d2cd9ea55.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202932756-3a52120b-a634-46ca-8e5a-89e2b63e50df.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202932857-82155100-69fe-4fb6-9184-6bd3006d29d2.png)

### 3. Flujo de consulta de Coleccionistas y detalle de coleccionista


CPU

![image](https://user-images.githubusercontent.com/99229818/202932948-d58b62e6-756d-4f7a-a49b-684d0313e7b2.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202932966-0b5369e7-a48a-4a08-8b7c-a339f638bc2a.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202932995-708bb9b7-9cd8-4a46-88c9-95ca96629da1.png)


## Pruebas después de micro-optimizaciones
### 1. Flujo de consulta de Álbumes y detalle de álbum

CPU

![image](https://user-images.githubusercontent.com/99229818/202933294-79df709d-f6ac-4085-b098-bd43230660dc.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202933356-8c031f9a-1f47-493c-837b-be9b866f4745.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202933406-e3ab47d9-3bff-4cc6-86ca-727d3d6a45e0.png)

### 2. Flujo de consulta de Artistas y detalle de artista

CPU

![image](https://user-images.githubusercontent.com/99229818/202933554-8a74afa9-0b80-450d-9e7b-f27fb4d43eaf.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202933584-970622df-4709-46a5-8f41-9aaeee38f154.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202933630-78800e5a-bc65-40a9-818c-607998a797ea.png)


### 3. Flujo de consulta de Coleccionistas y detalle de coleccionista

CPU

![image](https://user-images.githubusercontent.com/99229818/202933700-a666be43-2b2b-4a14-88dc-91b6c73bf470.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202933728-4649a7f8-73bb-4a6c-bb55-caeef1921b4d.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202933748-0656f063-99e8-4171-8d43-4b9d6cd0a680.png)





