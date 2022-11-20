# Micro-optimizaciones

## Puesta en común y votación

![Moviles-Equipo32-Retrospectiva Sprint 1  Estrella de mar](https://user-images.githubusercontent.com/98893623/202868345-4039fee9-809a-434f-9873-7025dfed399b.jpg)

## Consumo de Memoria

Los métodos para obtener las listas de álbumes, artistas y coleccionistas se implementaron instanciando la variable item en cada iteración del ciclo for sobre el JSONArray de respuesta:

![microoptimization-ciclo-getAlbums](https://user-images.githubusercontent.com/98719877/202927055-516c5c91-ad66-4dc2-93dd-6b6624c8762e.png)

![microoptimization-ciclo-getMusicians](https://user-images.githubusercontent.com/98719877/202927064-df3eb091-0808-4759-9c6f-28b2efae8e57.png)

![microoptimization-ciclo-getCollectors](https://user-images.githubusercontent.com/98719877/202927058-7b758890-0f84-4b18-9dbb-ffcaba811589.png)

Para evitar perder la referencia creada en cada iteración anterior, la cual solo será eliminada hasta que se active el garbage collector, simplemente se extrae la variable item del ciclo: 

