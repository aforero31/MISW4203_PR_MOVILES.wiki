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