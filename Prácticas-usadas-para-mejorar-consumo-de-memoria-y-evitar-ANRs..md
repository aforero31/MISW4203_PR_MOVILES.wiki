Entre las estrategias usadas para evitar ANRs, se implementó el uso de caché en las consultas de información. Además, se usaron coroutines para las solicitudes al api de las nuevas funcionalidades que creaban nuevos recursos en la API.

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

## Implementación de corrutinas para las nuevas funcionalidades de creación de recursos en la API

Las corrutinas se implementaron para las HUs de crear album y crear track asociado a album, que son requests de tipo POST a la API.

Las funciones que se ejecutan a partir de albumsRepository.createAlbum(album) y albumsRepository.addTracksToAlbum(_albumId, tracksToAdd) son suspend functions.

Creación de un nuevo album usando corrutinas:

```
    fun createAlbum( album: Album){
        try {
            viewModelScope.launch(Dispatchers.Default){
                withContext(Dispatchers.IO){
                    var newAlbum = albumsRepository.createAlbum(album)
                    _newAlbum.postValue(newAlbum)
                }
            }
        }
        catch (e: Exception){
            _eventNetworkError.value = true
        }
    }
```
Creación de canciones (Tracks) usando corrutinas:
```
    fun saveAllTracks(){
        try {
            viewModelScope.launch(Dispatchers.Default){
                withContext(Dispatchers.IO){
                    var newTracks = tracksForNewAlbumLiveData.value?.let {tracksToAdd ->
                        albumsRepository.addTracksToAlbum(_albumId ,
                            tracksToAdd
                        )
                    }
                    _tracksForNewAlbumLiveData.postValue(newTracks)
                }
            }
        }
        catch (e: Exception){
            _eventNetworkError.value = true
        }
    }
```

