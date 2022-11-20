# Micro-optimizaciones

## Micro-optimización: Overdraw
Poner valores de _null_ para el _background_ de los _layout_ con el fin de no pintar de nuevo el mismo fondo blanco en varios layouts.

Se observa el siguiente comportamiento en la forma en la que se "pinta" la UI, mostrando algunas áreas rojas:


![overdraw 1 initial](https://user-images.githubusercontent.com/98893623/202930279-3805abbf-27b9-4ff5-af73-e833a87057e3.jpeg)
![overdraw 2 initial](https://user-images.githubusercontent.com/98893623/202930280-7a3e2e73-03b2-4866-af01-3b3ec554fdca.jpeg)
![overdraw 3 initial](https://user-images.githubusercontent.com/98893623/202930281-c9f745e0-cc4d-4a30-b193-38d58fa096de.jpeg)
![overdraw 4 initial](https://user-images.githubusercontent.com/98893623/202930282-cf54e85f-5c32-4476-9a75-eb1ea93947bb.jpeg)

...


## Consumo de Memoria

Los métodos para obtener las listas de álbumes, artistas y coleccionistas se implementaron instanciando la variable item en cada iteración del ciclo for sobre el JSONArray de respuesta:

![microoptimization-ciclo-getAlbums](https://user-images.githubusercontent.com/98719877/202927055-516c5c91-ad66-4dc2-93dd-6b6624c8762e.png)

![microoptimization-ciclo-getMusicians](https://user-images.githubusercontent.com/98719877/202927064-df3eb091-0808-4759-9c6f-28b2efae8e57.png)

![microoptimization-ciclo-getCollectors](https://user-images.githubusercontent.com/98719877/202927058-7b758890-0f84-4b18-9dbb-ffcaba811589.png)

Para evitar crear referencias que se perderán en la siguiente iteración y que serán eliminadas hasta que se active el garbage collector, simplemente se extrae la variable item del ciclo: 

![microoptimization-ciclo-getAlbums-fixed](https://user-images.githubusercontent.com/98719877/202927619-a746dfcf-9cb8-493c-8824-5b26f1007cb3.png)

![microoptimization-ciclo-getMusicians-fixed](https://user-images.githubusercontent.com/98719877/202927754-881863ba-47a8-44f6-b90b-b7dd78a9eb9a.png)

![microoptimization-ciclo-getCollectors-fixed](https://user-images.githubusercontent.com/98719877/202927762-201be1b4-85f6-461d-973b-c8923c54bfe2.png)

## Implementación de Coroutines

Para evitar el bloqueo del hilo principal se implemento la librería de coroutines, esta permitirá a la aplicación comunicarse de forma asíncrona a la API, evitando así el bloqueo del hilo principal

Aquí se muestra como se implementó para la funcionalidad de GetAlbums:

NetworkAdapter

![Corrutinas1](https://user-images.githubusercontent.com/99229818/202930354-bc13027c-4e4c-4654-a6a3-e09e7fbe7c15.png)

Repository

![Corrutinas2](https://user-images.githubusercontent.com/99229818/202930384-19ba0266-9aaf-4513-b4d1-2046951c8d03.png)

ViewModel

![Corrutinas3](https://user-images.githubusercontent.com/99229818/202930400-666df955-c036-4b2c-a106-270d11dae640.png)

## Optimizaciones de performace con la herramienta Lint de Android

Al usar la herramienta evidenciamos que había recursos no usados, los cuales por sugerencia de Lint fueron elminados

![Lint1](https://user-images.githubusercontent.com/99229818/202930444-69171884-289f-4ebf-976b-1038e139f4a2.png)
![Lint2](https://user-images.githubusercontent.com/99229818/202930449-3d158364-0568-4c21-8776-ee544b28d687.png)

