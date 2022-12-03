# Aplicación bajo pruebas

|Nombre|Vinilos Mobile|
| :- | :- |
|Versión | 1.2.0 |
|Descripción | Versión para dispositivos móviles de la aplicación Vinilos de la empresa The Software Design Company. Utiliza un API Rest ya implementada con las funcionalidades de la versión web de Vinilos. |
| Funcionalidades | Durante el tercer sprint se implementaran las HU de Crear álbum y de asociar track a un álbum existente.|

## Arquitectura

Teniendo en cuenta el atributo de calidad facilidad de modificación, apoyando la separación de responsabilidades, la aplicación esta implementada siguiendo el patrón de arquitectura MVVM, además de los patrones Repository y Service Adapter, este último para encapsular la lógica relacionada con el API Rest.

![image](https://user-images.githubusercontent.com/98719877/205451408-4fa2a32e-29f7-4e51-a2e4-5883308d53e3.png)
# Contexto de la estrategia de pruebas

## Objetivos
* Ejecutar pruebas de extremo a extremo manuales de enfoque funcional positivo para validar y perfilar las HU del tercer sprint.
* Ejecutar pruebas de extremo a extremo automatizadas de enfoque funcional positivo para validar las HU implementadas en el tercer sprint.
* Ejecutar pruebas exploratorias con el fin de validar todas las funcionalidad implementadas hasta el 3er sprint.
* Ejecutar pruebas de accesibilidad y usabilidad de la app.

## Duración de la iteración (Sprint 3)
* Inicio:        21/11/2022
* Finalización:  04/12/2022

## Presupuesto de Pruebas

### Recursos Humanos

|**Recurso**|**Experiencia**|**Disponibilidad**|
| :- | :- | :- |
|Ingeniero de Pruebas de SW - Marlon Agón | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 11h |
|Ingeniero de Pruebas de SW - Cesar Solano | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 11h |
|Ingeniero de Pruebas de SW - Ana Lucia Forero | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 11h |
|Ingeniero de Pruebas de SW - Anderson Castiblanco | Ingeniero desarrollo full stack con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 11h |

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
|Pruebas E2E Manuales | Sistema | Funcionales Positivas | 1 |
|Pruebas E2E Automatizadas - Espresso | Sistema | Funcionales Positivas | 2 |
|Pruebas de Reconocimiento | Sistema | Funcionales Positivas | 3 |
|Pruebas Accesibilidad | Sistema | Funcionales Positivas | 4 |

## Distribución de Esfuerzo

Durante el tercer sprint, la distribución de esfuerzo se enfoca en la ejecución de pruebas de nivel de sistema, priorizando pruebas de extremo a extremo, tanto manuales como automatizadas, asíc omo pruebas exploratorias y de accesibilidad.

### Distribución de horas por ingeniero
44 horas totales, distribuidas en 5 horas la primera semana y 6 horas la segunda semana

|**Semana**|**Duración**|**Actividad**|
| :- | :- | :- |
| 1 | 2h | Revisar codelabs/tutoriales |
| 1 | 1h | Ejecutar pruebas E2E manuales para las historias de usuario del sprint. Nota: cada ingeniero de pruebas utilizará un emulador diferente para 
garantizar pruebas de fragmentación en 4 versiones diferentes |
| 1 | 1h | Implementar pruebas E2E para las historias de usuario del sprint |
| 1 | 1h | Ejecutar pruebas E2E para las historias de usuario del sprint |
| 2 | 1h | Ejecutar perfilamiento de la aplicación |
| 2 | 2h | Ejecutar pruebas de reconocimiento |
| 2 | 1h | Ejecutar pruebas de accesibilidad|
| 2 | 2h | Analizar y documentar resultados de las pruebas |
