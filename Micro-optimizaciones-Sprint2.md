# Micro-optimizaciones

## Anderson

...


## Consumo de Memoria

Los métodos para obtener las listas de álbumes, artistas y coleccionistas se implementaron instanciando la variable item en cada iteración del ciclo for sobre el JSONArray de respuesta:

![microoptimization-ciclo-getAlbums](https://user-images.githubusercontent.com/98719877/202927055-516c5c91-ad66-4dc2-93dd-6b6624c8762e.png)
![microoptimization-ciclo-getMusicians](https://user-images.githubusercontent.com/98719877/202927064-df3eb091-0808-4759-9c6f-28b2efae8e57.png)
![microoptimization-ciclo-getCollectors](https://user-images.githubusercontent.com/98719877/202927058-7b758890-0f84-4b18-9dbb-ffcaba811589.png)

Para evitar perder la referencia creada en cada iteración anterior, la cual solo será eliminada hasta que se active el garbage collector, simplemente se extrae la variable item del ciclo: 

![microoptimization-ciclo-getAlbums-fixed](https://user-images.githubusercontent.com/98719877/202927619-a746dfcf-9cb8-493c-8824-5b26f1007cb3.png)
![microoptimization-ciclo-getMusicians-fixed](https://user-images.githubusercontent.com/98719877/202927627-5e631ec6-23c1-463e-9cf6-c0b24108f6a2.png)
![microoptimization-ciclo-getCollectors-fixed](https://user-images.githubusercontent.com/98719877/202927634-a5614b8f-0a2c-47c7-9d61-beec73edf7e5.png)




