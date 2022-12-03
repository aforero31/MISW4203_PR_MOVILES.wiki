# Diseño Arquitectónico

## Patrón de arquitectura MVVM

La aplicación se implementa bajo los lineamientos del patrón de arquitectura Model-View-ViewModel con el propósito de separar las responsabilidades y facilitar el mantenimiento de la misma. 

## Patrones de diseño: Repository, Service Adapter

Para el acceso al API Rest y toda la lógica relacionada, se implementa el patrón de diseño Service Adapter y para el acceso a la capa Model y la lógica de negocio, además del manejo de los escenarios online/offline, se implementa el patrón de diseño Repository.

![Moviles drawio (1)](https://user-images.githubusercontent.com/98658496/200205584-a181e9cc-3aee-4ff7-8e5c-17e896200001.png)

Para los dos primeros sprints se implementan clases fragments, viewmodels, repositories, models y métodos de adaptador de servicio para las siguientes historias de usuario: 

|**Sprint**|**Historia de Usuario**|
| :- | :- |
| Sprint-1 | Consultar catálogo de álbumes |
| Sprint-1 | Consultar información detallada de un álbum |
| Sprint-1 | Consultar el listado de artistas |
| Sprint-2 | Consultar catálogo de coleccionistas |
| Sprint-2 | Consultar información detallada de un artista |
| Sprint-2 | Consultar información detallada de un coleccionista |
| Sprint-3 | Crear álbum |
| Sprint-3 | Asociar track a álbum |

## Diagrama de clases

![Diagrama de clases](https://user-images.githubusercontent.com/99229818/201451980-b252c61d-18cb-47d7-a714-5b6eeecf3568.PNG)

## Diagrama de paquetes

![image](https://user-images.githubusercontent.com/98719877/205451408-4fa2a32e-29f7-4e51-a2e4-5883308d53e3.png)

## Diagrama de componentes

![image](https://user-images.githubusercontent.com/98719877/205453057-7002e205-4177-4a32-bdf2-d275e2869fe7.png)


