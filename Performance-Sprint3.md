# Perfilamiento de App 

### Análisis de los datos obtenidos

* No se evidencia el impacto que tuvieron las micro-optimizaciones, se cree que puede deberse a la poca información que tiene la base de datos. La hipótesis es que, si hay una gran cantidad de datos los procesos mejorados podrían evidenciarse de mejor manera. Colocar el background en Null para algunas vistas no tuvo un efecto notorio en el desempeño
* El mayor pico de energía y CPU, esta en el envío y recepción de información al API, pero no es un consumo alto como para considerarse un bug.
* El consumo de memoria debería verse impactado ya que se implementó el guardado en caché de las consultas e imágenes, pero debido a la poca cantidad de información en la base de datos de la API, en el perfilamiento no se evidencia un gran cambio.

## ZTE 8030

### 1 .Flujo de crear álbum

General

![Crear Album General](https://user-images.githubusercontent.com/99229818/205467414-8f3cdfac-a649-49bc-822a-af55055fcd50.PNG)

CPU

![Crear Album CPU](https://user-images.githubusercontent.com/99229818/205467420-548f0988-99c6-4944-a43d-6940a4e3ce13.PNG)

Memoria

![Crear Album Memoria](https://user-images.githubusercontent.com/99229818/205467434-b7beedbf-9d6b-4ad3-95e6-d1024b4bb6c7.PNG)

Energía

![Crear Album Energía](https://user-images.githubusercontent.com/99229818/205467440-2f0d68ab-4ad8-4dda-915b-80caf799e61f.PNG)

### 2. Flujo de agregar 2 tracks

General

![Agregar canciones general](https://user-images.githubusercontent.com/99229818/205467455-861b9f72-7fb6-4d1e-a47f-e58ba8e5b36e.PNG)

CPU

![Agregar canciones CPU](https://user-images.githubusercontent.com/99229818/205467460-bbd16b8e-e45f-4d85-ad64-8a7847a5cbd0.PNG)

Memoria

![Agregar canciones Memoria](https://user-images.githubusercontent.com/99229818/205467465-e33f4ede-0c9d-4ffa-864a-654be7725751.PNG)

Energía

![Agregar canciones energía](https://user-images.githubusercontent.com/99229818/205467473-889a77d5-a057-4fdf-9bd6-cb1e67649705.PNG)

### 3. Flujo de consulta de Álbumes y detalle de álbum

CPU

![CPUAlbumes](https://user-images.githubusercontent.com/99229818/202932643-51639bd8-ade3-46c6-846c-fea78d505d13.PNG)

Memoria

![MemoriaAlbumes2](https://user-images.githubusercontent.com/99229818/202932553-cde363c6-0ae4-4ba6-a953-6b249b27b44a.PNG)

Energía

![EnergyAlbumes](https://user-images.githubusercontent.com/99229818/202932555-3c00ecf4-9507-4cb3-ad24-65fdae416f4b.PNG)


### 4. Flujo de consulta de Artistas y detalle de artista


CPU

![image](https://user-images.githubusercontent.com/99229818/202932809-f590d375-29f0-4f17-8219-3d4d2cd9ea55.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202932756-3a52120b-a634-46ca-8e5a-89e2b63e50df.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202932857-82155100-69fe-4fb6-9184-6bd3006d29d2.png)

### 5. Flujo de consulta de Coleccionistas y detalle de coleccionista


CPU

![image](https://user-images.githubusercontent.com/99229818/202932948-d58b62e6-756d-4f7a-a49b-684d0313e7b2.png)

Memoria

![image](https://user-images.githubusercontent.com/99229818/202932966-0b5369e7-a48a-4a08-8b7c-a339f638bc2a.png)

Energía

![image](https://user-images.githubusercontent.com/99229818/202932995-708bb9b7-9cd8-4a46-88c9-95ca96629da1.png)


