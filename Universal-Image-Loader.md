* [github](https://github.com/nostra13/Android-Universal-Image-Loader)
* [tutorial](http://nostra13android.blogspot.ru/2012/03/5-universal-image-loader-part-2.html)

 `ImageLoader` это singletone, поэтому чтобы получить единственный экземпляр класса надо вызвать метод `getInstance()`.
```java
ImageView imageView = ... // вьюха, где будет отображать картинку
String imageUrl = ... // URL картинки (н-р: "http://site.com/image.png", "file:///mnt/sdcard/img/image.jpg")
 
ImageLoader imageLoader = ImageLoader.getInstance(); // Получили экземпляр
imageLoader.init(ImageLoaderConfiguration.createDefault(context)); // Проинициализировали конфигом по умолчанию
imageLoader.displayImage(imageUrl, imageView); // Запустили асинхронный показ картинки
```