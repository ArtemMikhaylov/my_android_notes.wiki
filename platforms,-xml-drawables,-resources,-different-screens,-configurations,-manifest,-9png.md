**See Also**
* [String format](https://github.com/ArtemMikhaylov/my/wiki/Strings-in-JAVA#string-format)

**Links**
* [Описание состояний интерфейса в XML вместо кода для Android (библиотека)](http://habrahabr.ru/post/245273/)

**Page navigation**
* [platforms](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#platforms)
* [resources (different screens)](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#resources-different-screens)
* [Strings array xml](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#strings-array-xml)
* [Strings plurals xml](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#strings-plurals-xml)
* [Manifest](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#manifest)
* [drawable resources](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#drawable-resources)
* [9 png](https://github.com/ArtemMikhaylov/my/wiki/platforms,-xml-drawables,-resources,-different-screens,-configurations,-manifest,-9png#9-png)

```java
if (getResources().getConfiguration().orientation
                == Configuration.ORIENTATION_LANDSCAPE) {
```

### Platforms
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

```xml
values-v21  //установить отельные ресурсы для версии платформы (21 и выше)
```

### Resources (different screens)

Необходимо создать папку `res/layout-land`, а в ней создать layout файл с тем же именем, что и основной. Этот файл будет использован в горизонтальной ориентации.

* [**Android doc screens_support**](http://developer.android.com/guide/practices/screens_support.html)

```xml
res/layout/my_layout.xml              // layout for normal screen size ("default")
res/layout-normal                      //at least 470dp x 320dp
res/layout-large/my_layout.xml        // layout for large screen size ( at least 640dp x 480dp)
res/layout-xlarge/my_layout.xml       // layout for extra-large screen size (at least 960dp x 720dp)
res/layout-small  //(at least426dp x 320dp) 
```
```xml
res/layout-xlarge-land/my_layout.xml  // layout for extra-large in landscape orientation 
```
Но не всегада эти модификаторы удовлетворяют требованиям (Наример если вам нужно разделение на значении где-то 500dp, а не 470(normal)), кроме того судя по preview ANdroidStudio small вообще не отрабатывает. И система может получится слишком громоздкой и сложно поддерживаемой.

**ЛУЧШЕ ИСПОЛЬЗОВАТЬ:**

```xml
sw720dp  //smallestWidth  //меньшая из сторон экрана должна быть от 720dp и больше

w720dp   //Available screen width  //ширина экрана в текущей ориентации должна быть от 720dp и больше
//т.е. не надо делать -land и , система будет переключать лэйауты в зависимости от доступной ширины, а не ориентации, что более удобно и универсально

h720dp   // Available screen height   //то же как предыдущее, но с высотой
```
В AndroidStudio в preview для экранов прописаны характеристики плотности и расширения (высота ширина в px), 
чтобы определить высоту шириноу в dp можно использовать любое View устанавлявая ему размер в dp, и подгоняя под размер экрана. Полученные значения:
```xml
Nexux one (3.7" hdpi 480*800px)  // width = 320dp
Nexux s  (4.0" hdpi 480*800)    //width = 320dp
Galaxy nexus (4.7"  xhdpi 720*1280 px)  //width = 360dp
Nexus 5 (5.0" xxhdpi 1080*1920)  //width = 360dp
Nexus 6 (6.0"  1440*2560px)   //width = 410dp
```
Чтобы определить начиная с какого размера делать переход, можно так же использовать превью, и ограничивать лэйаут контента (или целевое view) через dp.



Для разных плотностей экрана: 
```xml
res/drawable-mdpi/my_icon.png         // bitmap for medium-density
res/drawable-hdpi/my_icon.png         // bitmap for high-density
res/drawable-xhdpi/my_icon.png        // bitmap for extra-high-density
res/drawable-xxhdpi/my_icon.png       // bitmap for extra-extra-high-density
```
Размерности иконок в папке google Для android:
* mdpi  32x32
* hdpi 48x48
* xhdpi 64x64
* xxhdpi 96x96

Недавно появились так же папки mipmap-hdpi..  etc, не понятно зачем, мб для того, чтобы собирать спецефичные apk для разных разрешений. Ссылки по mipmap folders:
* http://stackoverflow.com/questions/28065267/mipmap-vs-drawable-folders
* http://stackoverflow.com/questions/23935810/mipmap-drawables-for-icons
* http://android-developers.blogspot.co.uk/2014/10/getting-your-apps-ready-for-nexus-6-and.html


более подробно о разных плотностях экрана и ресурсах для них
* [Screen Density and drawable resources for ImageView](https://github.com/ArtemMikhaylov/my/wiki/ImageView#screen-density-and-drawable-resources-for-imageview)
* [Razreshenie screen, desteny coef. android, dp, px, different folders for res](https://github.com/ArtemMikhaylov/my/wiki/Screen,-Display,-Metrix,-px-dp#razreshenie-screen-desteny-coef-android-dp-px-different-folders-for-res)


Доступ к систем иконкам (начинаются с `ic`)

```xml
android:icon="@android:drawable/ic_menu_view"
```  
```java
//получаем значение ресурса
getResources().getString(R.string.tvBottomText);
```

### Strings array xml
```xml
<string-array name="planets_array"> 
<item>Mercury</item> 
<item>Venus</item> 
<item>Earth</item> 
<item>Mars</item> 
</string-array> 
```
Доступ из кода: 
```java
String[] planets = getResources().getStringArray(R.array.planets_array);
```
### Strings plurals xml
```xml
<plurals name="text_stats_playing"> 
<item quantity="zero">Играют %d человек</item> 
<item quantity="one">Играет %d человек</item> 
<item quantity="two">Играют %d человека</item> 
<item quantity="few">Играют %d человек</item> 
<item quantity="many">Играют %d человек</item> 
<item quantity="other">Играют %d человек</item> 
</plurals> 
```
Вызов из кода: 
```java
String playing = getResources().getQuantityString(R.string.text_stats_playing, 3);
```

### Manifest
* [Klimov Manifest](http://developer.alexanderklimov.ru/android/theory/AndroidManifestXML.php#meta-data)
* [Get metadata from manifest](http://blog.iangclifton.com/2010/10/08/using-meta-data-in-an-androidmanifest/)

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  package="com.example.readmetadata"
  android:versionCode="1"
  android:versionName="1.0">
    <application android:icon="@drawable/icon" android:label="@string/app_name">
        <activity android:name=".MainMenu" android:label="@string/app_name">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <meta-data android:name="my_api_key" android:value="mykey123" />
    </application>
    <uses-sdk android:minSdkVersion="3" android:targetSdkVersion="8" />
</manifest>
```

```java
try {
    ApplicationInfo ai = getPackageManager().getApplicationInfo(activity.getPackageName(), PackageManager.GET_META_DATA);
    Bundle bundle = ai.metaData;
    String myApiKey = bundle.getString("my_api_key");
} catch (NameNotFoundException e) {
    Log.e(TAG, "Failed to load meta-data, NameNotFound: " + e.getMessage());
} catch (NullPointerException e) {
    Log.e(TAG, "Failed to load meta-data, NullPointer: " + e.getMessage());         
}

```

### Permissions
* http://stackoverflow.com/questions/3476600/why-are-these-permissions-being-refused?answertab=votes#tab-top
* http://rupertrawnsley.blogspot.ru/2011/11/android-permissions-protection-levels.html
* http://stackoverflow.com/questions/19303633/android-permission-change-component-enabled-state
* http://developer.android.com/reference/android/content/pm/PermissionInfo.html
* http://stackoverflow.com/questions/14887948/android-create-new-system-permission-in-through-aosp-source-code/14887969#14887969
* http://stackoverflow.com/questions/13515197/android-permissions-protection-levels-18-and-50
* http://stackoverflow.com/questions/14348066/systemorsignature-protection-level
* http://stackoverflow.com/questions/5688352/signatureorsystem-permissions-on-custom-rom
* http://stackoverflow.com/questions/8130677/troubles-installing-programmatically-an-app-with-install-packages-permission-fro
* http://stackoverflow.com/questions/29138454/give-android-applciation-apk-file-root-access

Only apks in /system/priv-app can use "system"-level permissions. Prior to Kitkat, all apks on the system partition could use those permissions.

* [How To Install Any App As A System App On Android ](http://www.addictivetips.com/mobile/how-to-install-any-app-as-system-app-on-android/)

### kill process

* http://stackoverflow.com/questions/7502340/how-do-task-killers-work
* http://stackoverflow.com/questions/12036895/kill-another-application-in-android

Android permissions are separated to four groups:
- Regular
- Dangerous
- System or Signed
- Signed

Permissions in the first two groups can be granted to any application.

### Drawable Resources
* http://trickyandroid.com/simple-ripple-reveal-elevation-tutorial/
* [Android doc Drawable Resources](http://developer.android.com/guide/topics/resources/drawable-resource.html)
* [Android XML Drawables](http://megadarja.blogspot.ru/2011/03/android-xml-drawables.html)
* [klimov xml drawable](http://developer.alexanderklimov.ru/android/theory/shape.php)
* [http://stackoverflow.com/questions/15333529/how-to-provide-shadow-to-button](http://stackoverflow.com/questions/15333529/how-to-provide-shadow-to-button)

Рабочий (возможно за искл. закомменченого) background selector (проверено на LinearLayout'е)
```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <!--<item android:drawable="@color/selector_item_pressed" android:state_selected="true"></item>-->
    <item android:drawable="@color/selector_item_pressed" android:state_pressed="true"></item>
    <item android:drawable="@color/main_bkgr"></item>
</selector>``
```

Рамка с закругленными углами
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape>
            <stroke android:width="2dp" android:color="@color/theme_grey"/>
            <corners android:radius="5dp" />
            <padding android:bottom="7dp" android:left="7dp"
                android:right="7dp" android:top="7dp" />
        </shape>
    </item>
</selector>
```
Пунктирная горизонтальная линия
```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape android:shape="line">
            <stroke android:width="2dip"
                android:dashGap="3dip"
                android:dashWidth="8dip"
                android:color="@color/my_balck" />
        </shape>
    </item>
</selector>
```
```xml
<ImageView
                android:layout_width="match_parent"
                android:layout_height="3dp"
                android:src="@drawable/scissors_line"
                android:layerType="software"/>
```
Прямоугольник с закругленными краями
```xml
<shape>
            <solid android:color="@color/my_white"/>
            <corners android:radius="10dp" />
</shape>
```
круг
```xml
<shape
        xmlns:android="http://schemas.android.com/apk/res/android"
        android:shape="oval">

        <solid
            android:color="@color/drawer_header_bkgr"/>

        <size
            android:width="10dp"
            android:height="10dp"/>
    </shape>
```
Button Ripple effect (drawable-v21) (для обычного drawable просто меняем ripple на selector)
```xml
<ripple xmlns:android="http://schemas.android.com/apk/res/android"
    android:color="?android:colorControlHighlight">
    <item android:state_pressed="true">
        <shape android:shape="rectangle">
            <solid android:color="#6621425d"/>
            <corners android:radius="3dp"/>
        </shape>
    </item>
    <item android:state_pressed="false">
        <shape android:shape="rectangle">
            <solid android:color="#E3E3E3"/>
            <corners android:radius="3dp"/>
        </shape>
    </item>
</ripple>
```
Градиент по горизонтали (задается углом)
```java
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient android:type="linear"
        android:endColor="@color/main_gray"
        android:startColor="@color/dark_gray"
        android:angle="0.0" />
</shape>
```



### 9 png
ВАЖНО!!! 9.png если изображение слишком большое, то оно не тянется, оно УЖИМАЕТСЯ, и никакие 9.png правила тут не работают. !!!  

* [Android nine-patch — растягиваем андроида](http://habrahabr.ru/post/113623/)

ВАЖНО!!! 9.png нужно ставить на backgrownd ! не на src !

Если у изображение не должно быть контента, то отмечать зону контента(снизу и справа) не обязательно! 
Достаточно отметить зоны растяжения (верх/низ). Можно отметить по обеим сторонам, чтобы центр изображения находился на месте. А растяжение шло в обе стороны. (Пример в SBurger)




### Outlines
* http://stackoverflow.com/questions/24480425/android-l-fab-button-shadow
* http://stackoverflow.com/questions/26472955/how-to-use-setoutlineprovider-instead-of-setoutline-in-lollipop
* http://trickyandroid.com/simple-ripple-reveal-elevation-tutorial/

### Elevation
Работает только в android L, судя повсему, если тема установлена из support library, то уже никакой elevation не работает даже на api>20.  нужна тема видимо именно не из support library.