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

![image](https://user-images.githubusercontent.com/99229818/205468540-23da8106-7e81-4223-9a56-96592e20dc9d.png)

### 4. Flujo de consulta de Artistas y detalle de artista

![image](https://user-images.githubusercontent.com/99229818/205468642-dd7d1c59-26c9-4264-b753-901fc9a27092.png)

### 5. Flujo de consulta de Coleccionistas y detalle de coleccionista

![image](https://user-images.githubusercontent.com/99229818/205468791-72fabcd5-c37d-4609-984b-ba38381727e0.png)


