Entre las estrategias usadas para evitar ANRs, se implementó el uso de caché en las consultas de información. Además, se intentó usar coroutines para las solicitudes al api de las nuevas funcionalidades pero hubo dificultades en su implementación, por esto y por el corto tiempo del sprint se decidió no optar por su uso. 

## Implementación de Cache consulta de información

El uso de cache se adordó en dos estrategias

* Uso de cache para consulta de información: Se creó una clase cacheManager la cual se encarga de el guardado en una estructura tipo HashMap, se crearon métodos para el guardado de información tipo lista y sigle Object. El código es el siguiente:

```
class CacheManager(context: Context) {
    companion object{
        var instance: CacheManager? = null
        fun getInstance(context: Context) =
            instance ?: synchronized(this) {
                instance ?: CacheManager(context).also {
                    instance = it
                }
            }
    }
    private var cacheObjects: HashMap<String, List<Any>> = hashMapOf()
    private var cacheObject: HashMap<String, Any> = hashMapOf()
    fun addListToCache(key: String, cacheObject: List<Any>){
        if (!cacheObjects.containsKey(key)){
            cacheObjects[key] = cacheObject
        }
    }
    fun getListFromCache(key: String) : List<Any>{
        return if (cacheObjects.containsKey(key)) cacheObjects[key]!! else listOf<Any>()
    }

    fun addObjectToCache(key: String, cacheObject: Any){
        if (!this.cacheObject.containsKey(key)){
            this.cacheObject[key] = cacheObject
        }
    }
    fun getObjectFromCache(key: String) : Any? {
        return if (cacheObject.containsKey(key)) cacheObject[key]!! else null
    }
}

```

* Caché para la consulta de imágenes: se cambió por Glide la herramienta de procesar imágenes, además se agregó el caché para que en una segunda consulta pueda acceder al recurso rápidamente en memoria.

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

## Implementación de corutinas para las nuevas funcionalidades de creación de recursos en la API

