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

## Performing src in ImageView depends of attributes values

### Attribute `adjustViewBounds`
```xml
<ImageView         
        android:adjustViewBounds="false" //default/>
```
В случае `exact size (dp) (or match_parent)` судя по всему этот атрибут игнорируется. Но если хотя бы одна из сторон установлена в wrap_content, то чтобы не [поехала разметка](https://github.com/ArtemMikhaylov/myGuide/wiki/ImageView#how-crazy-bahaive-yourself-imageview), его необходимо установить в `true`. Тогда границы `ImageView `будут подогнаны под границы `src`. Исключения: `scaleType = matrix or center`, в данном случае лчше установить `false`, т.к. в противном случае обрезается больше чем должно по идее.

[еще про adjustViewBounds](http://developer.alexanderklimov.ru/android/views/imageview.php)


### 1) match_parent or exact value (dp) 
(Для src match_parent это все равно что exact value, просто в данном случае оно равно match_parent) Отображение зависит от атрибута [scaleType](https://developer.android.com/reference/android/widget/ImageView.ScaleType.html):
```xml
<ImageView
//сохраняя ratio, ресайзится размещаясь в центре, пока размеры одной из сторон не совпадут
android:scaleType="fitCenter" //default
//то же самое, но размещаясь в левом верхнем углу
android:scaleType="fitStart"
//то же самое, но размещаясь в правом нижнем углу
android:scaleType="fitEnd"
//сохраняя ratio, размещается в центре, но ресайзится только в случае если не влазит (тогда выглядит как fitCenter)
android:scaleType="centerInside"
//сохраняя ratio, помещается в центре, не ресайзится, если не влазит, то обрезается
android:scaleType="center"
//сохнаняя ratio, помещается в центре, ресайзится пока хотябы один размер не будет совпадать,
// а второй размер src будет совпадать или выходить за рамки ImageView (и обрезаться)
android:scaleType="centerCrop"
//сохраняя ratio, помещается в левом верхнем углу, не ресайзится, если не влазит, то обрезается
android:scaleType="matrix"
//не сохраняет ratio, растягивается пока все границы не совпадут
android:scaleType="fitXY"
/>
```




### wrap_content
ПРИ УСЛОВИИ ЧТО ХВАТАЕТ МЕСТА:
*  SRC отображается без каких-либо изменений
* Границы `ImageView `соответствуют границам SRC

ЕСЛИ МЕСТА НЕ ХВАТАЕТ, то src ресайзится с сохранением acspect ratio, см attribute adjustViewBounds


### Соответственно возможны различные варианты:

width - match parent height - wrap_content  - если мы хотим, чтобы картинки занимали всю ширину, а на высоту как получится. И наоборот для обратного эффекта. (т.к есть wrap_content, то нужно не забыть adjustViewBounds="true")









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

### How crazy bahaive yourself ImageView 
**Не нужно это читать, но если все таки нужно, то едет как то так:** _Если хотябы одна из сторон src не влазит в доступное пространство, то ImageView начинает вести себя довольно странно.  (ImageView ресайзится согласно доступному месту, не сохраняя соотношение сторон, в то время как src в нем  ресайзется соблюдая соотношение сторон, а ImageView по любой из сторон стремиться достич размера который был бы если бы места хватало. Херня получается)_ 