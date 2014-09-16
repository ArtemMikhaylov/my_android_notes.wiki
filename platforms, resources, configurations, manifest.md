* [Android dashboards statistic](https://developer.android.com/about/dashboards/index.html?utm_source=ausdroid.net)
* [Supporting Different Platform Versions](https://developer.android.com/training/basics/supporting-devices/platforms.html)
* [Build.VERSION_CODES](https://developer.android.com/reference/android/os/Build.VERSION_CODES.html)

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) 
```
```java
if(android.os.Build.VERSION.SDK_INT >= 11)
```
Note: When parsing XML resources, Android ignores XML attributes that aren’t supported by the current device. So you can safely use XML attributes that are only supported by newer versions without worrying about older versions breaking when they encounter that code.

Доступ к систем иконкам (начинаются с `ic`)

```xml
android:icon="@android:drawable/ic_menu_view"
```  

```java
if (getResources().getConfiguration().orientation
                == Configuration.ORIENTATION_LANDSCAPE) {
```

```java
//получаем значение ресурса
getResources().getString(R.string.tvBottomText);
```

### Drawable Resources

* [Klimov Manifest](http://developer.alexanderklimov.ru/android/theory/AndroidManifestXML.php#meta-data)
* [Android doc Drawable Resources](http://developer.android.com/guide/topics/resources/drawable-resource.html)
* [Android XML Drawables](http://megadarja.blogspot.ru/2011/03/android-xml-drawables.html)
* [klimov xml drawable](http://developer.alexanderklimov.ru/android/theory/shape.php)
* [Get metadata from manifest](http://blog.iangclifton.com/2010/10/08/using-meta-data-in-an-androidmanifest/)