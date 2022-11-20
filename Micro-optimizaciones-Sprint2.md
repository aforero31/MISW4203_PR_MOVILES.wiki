# Micro-optimizaciones

## Micro-optimización: Overdraw
Poner valores de _null_ para el _background_ de los _layout_ con el fin de no pintar de nuevo el mismo fondo blanco en varios layouts.

Se observa el siguiente comportamiento en la forma en la que se "pinta" la UI:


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

