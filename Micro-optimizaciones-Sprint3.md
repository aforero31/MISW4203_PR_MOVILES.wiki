# Micro-optimizaciones

## Análisis con Lint

Se ejecutó la herramienta Lint para hallar issues de performance.

El análisis arrojó recursos que no se están usando, los cuales fueron eliminados con la ayuda de la herramienta

![image](https://user-images.githubusercontent.com/99229818/205467809-1c41936d-b393-4852-9008-96f75adacdde.png)

Los otros hallazgos se intentaron solucionar, pero al ejecutar las acciones sugeridas por la herramienta la aplicación dejaba de funcionar

## Caché para la consulta de imágenes

Se cambió por Glide la herramienta de procesar imágenes, además se agregó el caché para que en una segunda consulta pueda acceder al recurso rápidamente en memoria.

```
@BindingAdapter("imageUrl")
fun bindImage(imgView: ImageView, cover: String?) {

    if (cover != null) {
        Glide.with(imgView.context)
            .load(cover.toUri().buildUpon().scheme("https").build())
            .apply(
                RequestOptions()
                .diskCacheStrategy(DiskCacheStrategy.ALL))
            .into(imgView)
    }

}
```

## Eliminación de importaciones y declaraciones no usadas
<img width="481" alt="image" src="https://user-images.githubusercontent.com/98893623/205468162-017b53db-5a38-4b26-b586-df5580480b09.png">
<img width="481" alt="image" src="https://user-images.githubusercontent.com/98893623/205468178-0b0eee09-aa0a-4433-86e1-ac39c627cd3a.png">
<img width="610" alt="image" src="https://user-images.githubusercontent.com/98893623/205468189-a0228bf1-6e44-4586-8890-43fa309d196a.png">
<img width="324" alt="image" src="https://user-images.githubusercontent.com/98893623/205468302-2d09882d-10c7-4cf6-95ef-126aa1f83903.png">

