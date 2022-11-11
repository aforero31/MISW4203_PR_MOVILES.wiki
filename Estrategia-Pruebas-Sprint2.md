# Aplicación bajo pruebas

|Nombre|Vinilos Mobile|
| :- | :- |
|Versión | 1.1.0 |
|Descripción | Versión para dispositivos móviles de la aplicación Vinilos de la empresa The Software Design Company. Utiliza un API Rest ya implementada con las funcionalidades de la versión web de Vinilos. |
| Funcionalidades | Durante el primer y segundo sprint de desarrollo de la aplicación se implementan las siguientes historias de usuario: Consultar catálogo de álbumes, Consultar información detallada de un album, Consultar el listado de artistas, Consultar información detallada de un artista, Consultar catálogo de coleccionistas y Consultar información detallada de un coleccionista |


## Arquitectura

Teniendo en cuenta el atributo de calidad facilidad de modificación, apoyando la separación de responsabilidades, la aplicación esta implementada siguiendo el patrón de arquitectura MVVM, además de los patrones Repository y Service Adapter, este último para encapsular la lógica relacionada con el API Rest.

![image](https://user-images.githubusercontent.com/98719877/201435114-1b081d74-8970-45e2-b73a-b643101abd4e.png)

# Contexto de la estrategia de pruebas

## Objetivos
* Ejecutar pruebas de extremo a extremo manuales de enfoque funcional positivo para validar las HU implementadas en el primer y segundo sprint.
* Ejecutar pruebas de extremo a extremo automatizadas de enfoque funcional positivo para validar las HU implementadas en el primer y segundo sprint.

## Duración de la iteración (Sprint1)
* Inicio:        07/11/2022
* Finalización:  20/11/2022

## Presupuesto de Pruebas

### Recursos Humanos

|**Recurso**|**Experiencia**|**Disponibilidad**|
| :- | :- | :- |
|Ingeniero de Pruebas de SW - Marlon Agón | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 10h |
|Ingeniero de Pruebas de SW - Cesar Solano | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 10h |
|Ingeniero de Pruebas de SW - Ana Lucia Forero | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 10h |
|Ingeniero de Pruebas de SW - Anderson Castiblanco | Ingeniero desarrollo full stack con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 10h |

### Recursos Computacionales
|**Recurso**|**Características**|**Cantidad**|
| :- | :- | :- |
|Laptop Lenovo | AMD Ryzen 7 1.8GHz, 16GB RAM, 480GB SDD | 1 |
|Laptop Lenovo | Intel(R) Core(TM) i5-10400, 32GB RAM, 500GB SDD | 1 |
|Laptop Lenovo | Intel(R) Core(TM) i7-1165G7 2.80GHz, 16GB RAM, 480GB SDD | 1 |
|MacBook Pro | Apple M1 2,6 GHz 8-core, 8GB RAM, 480GB SSD | 1 |

### Recursos Económicos para la contratación de servicios/personal:
No aplica para este presupuesto.

## TNT (Técnicas/Niveles/Tipos) de pruebas:

|**Técnica**|**Nivel**|**Tipo**|**Objetivo**|
| :- | :- | :- | :- |
|Pruebas E2E manuales | Sistema | Funcionales Positivas | 1 |
|Pruebas E2E automatizadas - Espresso | Sistema | Funcionales Positivas | 2 |

## Distribución de Esfuerzo

Durante el segundo sprint, la distribución de esfuerzo se enfoca en la ejecución de pruebas de nivel de sistema, priorizando pruebas de extremo a extremo, tanto manuales como automatizadas, directamente en los emuladores configurados en las máquinas de cada desarrollador.

### Distribución de horas por ingeniero
32 horas totales, distribuidas en 4 horas semanales durante 2 semanas

|**Semana**|**Duración**|**Actividad**|
| :- | :- | :- |
| 1 | 1h | Revisar codelabs/tutoriales herramienta Espresso |
| 1 | 1h | Revisar codelabs/tutoriales herramienta Espresso |
| 1 | 1h | Configurar emuladores Lollipop (API-22), Marshmallow (API-23), Nougat (API-25), Oreo (API-27), Pie (API-28) y Tiramisu (API-33) |
| 2 | 1h | Ejecutar pruebas E2E manuales para las historias de usuario del sprint. Nota: cada ingeniero de pruebas utilizará un emulador diferente para garantizar pruebas de fragmentación en 4 versiones diferentes |
| 2 | 2h | Implementar pruebas E2E para las historias de usuario del sprint |
| 2 | 1h | Ejecutar pruebas E2E para las historias de usuario del sprint |
| 2 | 1h | Analizar y dcoumentar resultados de las pruebas |
