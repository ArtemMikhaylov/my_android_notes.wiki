* [Экономим память: Picasso vs UniversalImageLoader](http://habrahabr.ru/post/218453/)
* [ImageLoaders: Продолжение](http://habrahabr.ru/post/219855/)
* [github UIL](https://github.com/nostra13/Android-Universal-Image-Loader)
* [tutorial UIL](http://nostra13android.blogspot.ru/2012/03/5-universal-image-loader-part-2.html)
* [GitHub Ion ](https://github.com/koush/ion)

 `ImageLoader` это singletone, поэтому чтобы получить единственный экземпляр класса надо вызвать метод `getInstance()`. Перед использованием ImageLoader'а , необходимо проинициализировать его конфигурацией - `ImageLoaderConfiguration`, с помощью метода `init(...)`. Ну а дальше можно со спокойной душой юзать все вариации метода `displayImage(...)`.

Т.к. ImageLoader - синглтон, то инициализировать его нужно один раз за запуск приложения. Я бы рекомендовал делать это в перегруженном Application.onCreate().
```java
public class BullshitApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        initImageLoader(getApplicationContext());
    }
    //самый простой вариант
    public static void initImageLoader(Context context) {
        ImageLoader imageLoader = ImageLoader.getInstance(); // Получили экземпляр
        imageLoader.init(ImageLoaderConfiguration.createDefault(context)); // Проинициализировали конфигом по умолчанию
    }
}
```
Затем в месте применения (сафмый простой вариант)
```java
ImageView imageView = ... // вьюха, где будет отображать картинку
String imageUrl = ... // URL картинки (н-р: "http://site.com/image.png", "file:///mnt/sdcard/img/image.jpg")
ImageLoader imageLoader = ImageLoader.getInstance(); // Получили экземпляр
imageLoader.displayImage(imageUrl, imageView); // Запустили асинхронный показ картинки
```
### Sample using displayOptions
```java
    private ImageLoader imageLoader;
    private DisplayImageOptions imageOptions;

    private void setDisplayImageOptions() {
        imageLoader = ImageLoader.getInstance();
        imageOptions = new DisplayImageOptions.Builder()
//                .showImageOnLoading(R.drawable.placeholder_272)
//                .showImageOnFail(R.drawable.placeholder_272)
//                .showImageForEmptyUri(R.drawable.placeholder_272)
                .cacheInMemory(true)
                .cacheOnDisk(true)                
                .resetViewBeforeLoading(true)
                .build();
    }

    imageLoader.displayImage(photoUri.toString(), ivPhoto, imageOptions);
```
Also for DisplayImageOptions: 
```java
.considerExifParams(false) // default
```