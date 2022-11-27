# Aplicación bajo pruebas

|Nombre|Vinilos Mobile|
| :- | :- |
|Versión | 1.2.0 |
|Descripción | Versión para dispositivos móviles de la aplicación Vinilos de la empresa The Software Design Company. Utiliza un API Rest ya implementada con las funcionalidades de la versión web de Vinilos. |
| Funcionalidades | Durante el tercer sprint se implementaran las HU de Crear álbum y de asociar track a un álbum existente.|


## Arquitectura

Teniendo en cuenta el atributo de calidad facilidad de modificación, apoyando la separación de responsabilidades, la aplicación esta implementada siguiendo el patrón de arquitectura MVVM, además de los patrones Repository y Service Adapter, este último para encapsular la lógica relacionada con el API Rest.

![image](https://user-images.githubusercontent.com/98719877/201435114-1b081d74-8970-45e2-b73a-b643101abd4e.png)

# Contexto de la estrategia de pruebas

## Objetivos
* Ejecutar pruebas de extremo a extremo manuales de enfoque funcional positivo para validar y perfilar las HU del tercer sprint.
* Ejecutar pruebas de extremo a extremo automatizadas de enfoque funcional positivo para validar las HU implementadas en el tercer sprint.
* Ejecutar pruebas exploratorias con el fin de validar todas las funcionalidad implementandas hasta el 3er sprint.
* Ejecutar pruebas de accesibilidad y usabilidad de la app.

## Duración de la iteración (Sprint 3)
* Inicio:        21/11/2022
* Finalización:  04/12/2022

## Presupuesto de Pruebas

### Recursos Humanos

|**Recurso**|**Experiencia**|**Disponibilidad**|
| :- | :- | :- |
|Ingeniero de Pruebas de SW - Marlon Agón | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 12h |
|Ingeniero de Pruebas de SW - Cesar Solano | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 12h |
|Ingeniero de Pruebas de SW - Ana Lucia Forero | Ingeniero desarrollo backend con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 12h |
|Ingeniero de Pruebas de SW - Anderson Castiblanco | Ingeniero desarrollo full stack con experiencia en pruebas unitarias y E2E automatizadas para aplicaciones web. | 12h |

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
48 horas totales, distribuidas en 7 horas la primera semana y 5 horas la segunda semana

|**Semana**|**Duración**|**Actividad**|
| :- | :- | :- |
| 1 | 3h | Revisar codelabs/tutoriales |
| 1 | 2h | Configurar emuladores Lollipop (API-22), Marshmallow (API-23), Nougat (API-25), Oreo (API-27), Pie (API-28) y Tiramisu (API-33) |
| 2 | 2h | Ejecutar pruebas E2E manuales para las historias de usuario del sprint. Nota: cada ingeniero de pruebas utilizará un emulador diferente para garantizar pruebas de fragmentación en 4 versiones diferentes |
| 2 | 1h | Implementar pruebas E2E para las historias de usuario del sprint |
| 2 | 2h | Ejecutar pruebas E2E para las historias de usuario del sprint |
| 2 | 1h | Ejecutar perfilamiento de la aplicación |
| 2 | 1h | Analizar y documentar resultados de las pruebas |
