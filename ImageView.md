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
        android:scaleType="любой"    
        android:adjustViewBounds="любой"
/>
```
ПРИ УСЛОВИИ ЧТО ХВАТАЕТ МЕСТА:
*  SRC ОТОБРАЖАЕТСЯ БЕЗ КАКИХ ЛИБО ИЗМЕНЕНИЙ
* Границы `ImageView `соответствуют границам SRC

ЕСЛИ МЕСТА НЕ ХВАТАЕТ, НО ТЕМ НИ МЕНИЕ НУЖНО ИСПОЛЬЗОВАТЬ `WRAP_CONTENT`, ТО 
* Чтобы неехала разметка, надо обязательно использовать:
```xml
<ImageView
        //Set this to true if you want the ImageView to adjust its bounds to preserve the aspect ratio of its drawable. 
        android:adjustViewBounds="true"/>
```
Если `true`, то границы `ImageView `будут подогнаны под граници `src`

_**Note**: В некоторых случаях `android:adjustViewBounds="true"` может не сработать, например, если у `ImageView `установлен атрибут `layout_width="0dip"`. В таком случае поместите `ImageView `в `RelativeLayout `или `FrameLayout `и используйте значение 0dip для этих контейнеров._



**ЭТО можно не читать, результаты эксперемента**
Если хотябы одна из сторон src не влазит в доступное пространство, то ImageView начинает вести себя довольно странно.  _(ImageView ресайзится согласно доступному месту, не сохраняя соотношение сторон, в то время как src в нем  ресайзется соблюдая соотношение сторон, а ImageView по любой из сторон стремиться достич размера который был бы если бы места хватало. Херня получается)_ 






Если with and height - `wrap_content`, тогда `imageView `соответствуют размеру ресурса. 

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
