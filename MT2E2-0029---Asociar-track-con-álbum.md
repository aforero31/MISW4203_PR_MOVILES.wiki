# Agregar Track

## Dispositivos
Pixel 5 - API 30

## Resultados
* Al crear el álbum, después de generar el registro, se habilita un formulario para la asociación de track al álbum.
* El formulario presenta la siguiente información:
> * Nombre de la canción
> * Duración: Minutos
> * Duración: Segundos
* Se muestra un botón Agregar canción, que genera el registro asociado al álbum.
* Cuando se da clic en el botón Agregar Canción, se observa que se muestra un listado de registros después de los botones con la información anteriormente capturada.
* Se muestra un botón Guardar canciones, que cierra el registro del álbum con sus respectivas canciones.
* Cuando se da clic en el botón Guardar canciones, el sistema genera el registro en la API y retorna al usuario al formulario de creación de álbum.

## Defectos
* El formulario no genera validación de campos: Obligatoriedad, Tipos de campos, Campos vacíos.
* Si no se diligencia información y se da clic en el botón Agregar Canción, el sistema genera el registro vacío.
* El sistema no presenta mensaje informativo de creación exitosa/fallida del registro.
* Al dar clic en el botón Guardar Canciones, el sistema no lo redirige al detalle de álbum, sino al formulario de creación de álbumes.


## Mejoras
* Implementar diseño propuesto.

## Pantallazos
<img width="221" alt="Add_track" src="https://user-images.githubusercontent.com/98658496/205470365-c9ba687b-03b9-454f-97e0-78c9d0437791.png">
<img width="220" alt="AdicionarTrack" src="https://user-images.githubusercontent.com/98658496/205470521-0f9f7ad1-3bb9-41ad-8484-030c39cf1b08.png">
