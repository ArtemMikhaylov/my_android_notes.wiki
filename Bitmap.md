Каждая точка изображения преставлена в виде 4-байтного целого числа. Сначала идёт байт прозрачности - значение 0 соответствует полной прозрачности, а 255 говорит о полной непрозрачности.
Следующие три байта отвечают за красный, зелёный и синий цвет.

```java
//decodeResource(Resources res, int id)
Bitmap mBitmap = BitmapFactory.decodeResource(getResources(), R.drawable.catpic); //Bitmap из русурса

int mPhotoWidth = mBitmap.getWidth();  
int mPhotoHeight = mBitmap.getHeight();

imageView.setImageBitmap(mBitmap);  // присваиваем ImageView

Drawable drawable = new BitmapDrawable(mBitmap); //процес конвертации из Bitmap в Drawable  !Depricated!

```
`public static Bitmap createScaledBitmap (Bitmap src, int dstWidth, int dstHeight, boolean filter)`
В последнем параметре у метода идёт булева переменная, отвечающая за сглаживание пикселей. Обычно его применяют, когда маленькое изображение увеличивают в размерах, чтобы улучшить качество картинки. При уменьшении, как правило, в этом нет такой необходимости.
```java
int halfWidth = width / 2;
int halfHeight = height / 2;
//получаем маштабированный bitmap
Bitmap bmHalf = Bitmap.createScaledBitmap(bmOriginal, halfWidth, halfHeight, false); 
```
```java
//public static Bitmap createBitmap (int width, int height, Bitmap.Config config)
//Создаем изменяемый Bitmap нужного размера, я так понимаю значения в массиве пикселей будут по умолчанию (прозрачный прямоугольник видимо)
Bitmap bitmap = Bitmap.createBitmap(halfWidth, halfHeight, Bitmap.Config.ARGB_8888);
```
```java 
//Returns in pixels[] a copy of the data in the bitmap
public void getPixels (int[] pixels, int offset, int stride, int x, int y, int width, int height)
```
* `offset`    -	The first index to write into pixels[] 
* `stride	` - The number of entries in pixels[] to skip between rows (must be >= bitmap's width). Can be negative. //Типа кол-во пикселей в строке, т.е. ширина. Чем не хватило одного аргумента width? - не знаю
* `x`	The x coordinate of the first pixel to read from the bitmap
* `y`	The y coordinate of the first pixel to read from the bitmap
* `width` The number of pixels to read from each row
* `height` The number of rows to read

```java
//Replace pixels in the bitmap with the colors in the array
public void setPixels (int[] pixels, int offset, int stride, int x, int y, int width, int height)
```
* `pixels	`	The colors to write to the bitmap
* `offset` The index of the first color to read from pixels[]
* `stride` The number of colors in pixels[] to skip between rows. Normally this value will be the same as the width of the bitmap, but it can be larger (or negative).
* `x`	The x coordinate of the first pixel to write to in the bitmap.
* `y`	The y coordinate of the first pixel to write to in the bitmap.
* `width`	The number of colors to copy from pixels[] per row
* `height`	The number of rows to write to the bitmap


Код ниже не оптимален (Климов)  //говнокод наверно
```java
// Выводим верхнюю левую четвертинку картинки
Bitmap bmUpRightPartial = Bitmap.createBitmap(halfWidth, halfHeight, Bitmap.Config.ARGB_8888);
int[] pixels = new int[halfWidth * halfHeight];
bmOriginal.getPixels(pixels, 0, halfWidth, 0, 0, halfWidth, halfHeight);
bmUpRightPartial.setPixels(pixels, 0, halfWidth, 0, 0, halfWidth, halfHeight);
image2.setImageBitmap(bmUpRightPartial);
// Выводим нижнюю правую четвертинку
Bitmap bmDownRightPartial = Bitmap.createBitmap(halfWidth, halfHeight, Bitmap.Config.ARGB_8888);
int[] pixels5 = new int[halfWidth * halfHeight];
bmOriginal.getPixels(pixels5, 0, halfWidth, halfWidth, halfHeight, halfWidth, halfHeight);
bmDownRightPartial.setPixels(pixels5, 0, halfWidth, 0, 0, halfWidth, halfHeight);
image2.setImageBitmap(bmDownRightPartial);
// Центр 1/4
Bitmap bmCenterPartial = Bitmap.createBitmap(halfWidth, halfHeight, Bitmap.Config.ARGB_8888);
int[] pixels = new int[halfWidth * halfHeight];
bmOriginal.getPixels(pixels, 0, halfWidth, halfWidth / 2, halfHeight / 2, halfWidth, halfHeight);
bmCenterPartial.setPixels(pixels, 0, halfWidth, 0, 0, halfWidth, halfHeight);
image2.setImageBitmap(bmCenterPartial);
```

Изображение можно сохранить, например, на SD-карту в виде файла (кусок кода):
```java
FileOutputStream fos = new FileOutputStream(dirname + "cat.jpg");
mBitmap.compress(CompressFormat.JPEG, 75, fos);
fos.flush();
fos.close();
```

Учитывая ограниченные возможности памяти у мобильных устройств, следует быть осторожным при использовании объекта Bitmap во избежание утечки памяти. Не забывайте освобождать ресурсы при помощи метода recycle(), если вы в них не нуждаетесь. Например:
```java
Bitmap image = ..... (ваш код)
...

if(image != null) {
    image.recycle();
    image = null;
}
```


http://developer.alexanderklimov.ru/android/catshop/bitmap.php
http://developer.alexanderklimov.ru/android/catshop/bitmapfactory.php
http://sunil-android.blogspot.ru/2013/08/out-of-memory-exception-during-decode.html

http://forum.startandroid.ru/viewtopic.php?f=32&t=1434

Если у тебя битмап, то можно вот так:
Bitmap croppedImage = Bitmap.createBitmap(sourceImage, <x coordinate of the first pixel>, <y coordinate of the first pixel>, width, height);