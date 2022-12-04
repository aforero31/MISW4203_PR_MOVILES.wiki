# Crear Álbum

## Dispositivos
Pixel 5 - API 30
## Resultados
* Al ingresar a la opción Coleccionista/Crear Álbum se evidencia que lo dirige a un formulario para la creación de un nuevo registro.
* Al ingresar al formulario se evidencia los siguientes elementos:
> * Nombre del álbum
> * Cover
> * Fecha de lanzamiento
> * Descripción
> * Genero
> * Disquera
> * Botón Crear álbum

## Defectos
* En el titulo de la vista aparece el nombre create_album_fragment
* El formulario no valida la obligatoriedad de campos informando al usuario en la pantalla sobre esto. 
* Al dar clic sobre el botón Crear Álbum con los campos vacíos, el sistema genera una excepción no controlada y cierra la aplicación.
* Cuando se diligencia la información solicitada, si no corresponde a los valores de las enumeraciones, al dar clic el sistema cierra la aplicación de manera inesperada.
* Cuando se da clic en el botón Crear álbum, la primera vez no generan ninguna acción.
* Cuando se da clic en Crear álbum, el sistema no informa si generó o no la creación del registro.

## Mejoras
* Implementar el diseño propuesto.

## Pantallazos
<img width="221" alt="MenuCrearAlb" src="https://user-images.githubusercontent.com/98658496/205468419-1a1ffa06-34f2-4d93-9766-2e7bd9788686.png">
<img width="218" alt="Formulario" src="https://user-images.githubusercontent.com/98658496/205468405-da1dbe58-c539-4cc4-a7a2-c585eaf0ab6d.png">
<img width="227" alt="FormularioDiligenciado" src="https://user-images.githubusercontent.com/98658496/205468408-7b401eae-ae2f-43da-a8e7-a95748f2dd57.png">
<img width="233" alt="Error" src="https://user-images.githubusercontent.com/98658496/205468415-297edae9-f34c-449c-80f5-40ba5a722cf2.png">

