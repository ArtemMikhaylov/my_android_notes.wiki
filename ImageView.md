**See also**
* [Density, Display, Metrix, px dp, Screen](https://github.com/ArtemMikhaylov/myGuide/wiki/Screen,-Display,-Metrix,-px-dp)
* [Bitmap, Imgages](https://github.com/ArtemMikhaylov/myGuide/wiki/Bitmap,-images)


**Page naviagation**



**Links**
* [**Android developers ImageView**](http://developer.android.com/reference/android/widget/ImageView.html)
* [Klimov ImageView](http://developer.alexanderklimov.ru/android/views/imageview.php)
* [Klimov, Определяем касания, Получить цвет картинки в месте касания, изменяем размеры картинки двумя пальцами](http://developer.alexanderklimov.ru/android/views/imageview-advanced.php)

```java
public class ImageView extends View
```

### Screen Density and drawable resources for ImageView
Если в папке `drawable-desteny` нету ресурсы для данного dpi девайса, то ресурс будет автоматически ресайзен на коэф dpi девайса из ресуса в другой папке. Ресурсы в папке drawabel без потфикса считаются системой baseline, i.e. mdpi.  (Напр если ресурс лежит только в drawable без постфикса, а девайс hdpi, то ресурс будет автоматически увеличен на коэф. 1,5)

Если же есть ресурс в папке, соответствующей density devic'a, то при imageView width heith wrap_content, и если ему хватает места на экране, то он будет показан без изменений, т.е. будет перенесен на экран попиксельно.

### XML ImageView

Судя по всему нет разницы устанавливать изображение через атрибут `src `или `backgraound`. Но по идее правильно через `src`.

### Отображение src в ImageView в зависимости от значений атрибутов

* [ImageView.ScaleType](https://developer.android.com/reference/android/widget/ImageView.ScaleType.html)

1. 
```xml
<ImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:scaleType="любой/не указан-default(fitCenter)"     
        android:adjustViewBounds="любой/не указан. default(false)"
/>
```
ПРИ УСЛОВИИ ЧТО ХВАТАЕТ МЕСТА:
*  SRC отображается без каких-либо изменений
* Границы `ImageView `соответствуют границам SRC


ЕСЛИ МЕСТА НЕ ХВАТАЕТ, и используется `WRAP_CONTENT`, то вся разметка едет:

**Не нужно это читать, но если все таки нужно, то едет как то так:** _Если хотябы одна из сторон src не влазит в доступное пространство, то ImageView начинает вести себя довольно странно.  (ImageView ресайзится согласно доступному месту, не сохраняя соотношение сторон, в то время как src в нем  ресайзется соблюдая соотношение сторон, а ImageView по любой из сторон стремиться достич размера который был бы если бы места хватало. Херня получается)_ 
 
* ЧТОБЫ РАЗМЕТКА НЕ ЕХАЛА:
```xml
<ImageView         
        android:adjustViewBounds="true"/>
```
Если `true`, то границы `ImageView `будут подогнаны под граници `src` (либо в случаях scaleType = matrix or center, границы src могут выходить за границы ImageView, если не хватает места, в данном случае лчше установить false, т.к. в противном случае обрезается больше чем должно по идее)

_**Note**: В некоторых случаях `android:adjustViewBounds="true"` может не сработать, например, если у `ImageView `установлен атрибут `layout_width="0dip"`. В таком случае поместите `ImageView `в `RelativeLayout `или `FrameLayout `и используйте значение 0dip для этих контейнеров._


2.  Заданы жесткие размеры в dp/px 


3. 
```xml
<ImageVie
        android:layout_width="match_parent" or dp
        android:layout_height="match_parent"/>
```
в данном случае атрибут adjustViewBounds ни как не влияет на отображение, видимо он игнорируется в случае matchParent. Ну а по scaleTyp'ам ситуация стандартная. 

Соответственно возможны различные варианты:

width - match parent height - wrap_content  - если мы хотим, чтобы картинки были занимали всю ширину, а на высоту как получится. И наоборот для обратного эффекта. (т.к есть wrap_content, то нужно не забыть adjustViewBounds="true")








Если один из них match_parent, а другой wrap_content, или оба match_parent

Если же заданы размеры, то ресурс будет ресайзится в соответствии с атрибутом `android:scaleTyp`

Нужно понять, как ведет себя изображение в ImageView, и как этим отображением можно управлять.

**Решение по растягиванию Image на определенный dp (по высоте или по ширине)**

В данном случае ресурс по высоте будет рстянут/ужат на layout_height. в ширину же он изменится пропорционально изменению высоты (ratio не измениться), т.е. он может вылести за границы.


```xml
<LinearLayout
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:orientation="horizontal"
        android:gravity="center_horizontal">

        <ImageView
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:scaleType="fitCenter"
            android:adjustViewBounds="true"
            android:id="@+id/productsPicture"
            android:src="@drawable/empty_image"
            android:layout_margin="@dimen/detail_item_side_margin"/>

    </LinearLayout>
```

### Java ImageView

```xml
setImageResource(int resId) — загружает изображение по идентификатору ресурса
setImageBitmap(Bitmap bitmap) — загружает растровое изображение
setImageDrawable(Drawable drawable) - загружает готовое изображение
setImageURI(Uri uri) — загружает изображение по его URI
```

Также вам часто придется использовать методы, связанные с размерами и масштабированием: 
```java
setMaxHeight(), 
setMaxWidth(), 
getMinimunHeight(), 
getMinimunWidth(), 
getScaleType(), 
setScaleType().
```
