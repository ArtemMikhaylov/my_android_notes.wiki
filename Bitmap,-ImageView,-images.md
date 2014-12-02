* [ImageView](https://github.com/ArtemMikhaylov/myGuide/wiki/Bitmap,-ImageView,-images#imageview)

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
//кадрируем центр картинки размером с четвертинку
int[] pixels = new int[halfWidth * halfHeight];
bmOriginal.getPixels(pixels, 0, halfWidth, halfWidth/2, halfHeight/2, halfWidth, halfHeight);
bitmap.setPixels(pixels, 0, halfWidth, 0, 0, halfWidth, halfHeight);
ivTwo.setImageBitmap(bitmap);
```

```java
int pixelColor = bitmap.getPixel(x, y);
// получим информацию о прозрачности
int pixelAlpha = Color.alpha(pixelColor);
// получим цвет каждого пикселя
int pixelRed = Color.red(pixelColor);
int pixelGreen = Color.green(pixelColor);
int pixelBlue = Color.blue(pixelColor);
//public static int argb (int alpha, int red, int green, int blue)
int newPixel = Color.argb(225, 225, 0, 0);        
bitmap.setPixel(x, y, newPixel);
```
[Меняем цвет каждого пикселя](http://developer.alexanderklimov.ru/android/catshop/bitmap.php)

Изображение можно сохранить, например, на SD-карту в виде файла (кусок кода):
```java
FileOutputStream fos = new FileOutputStream(dirname + "cat.jpg");
mBitmap.compress(CompressFormat.JPEG, 75, fos);
fos.flush();
fos.close();
```
Конвертируем Bitmap в байтовый массив и обратно
```java
public byte[] getByteArrayfromBitmap(Bitmap bitmap) {
	ByteArrayOutputStream bos = new ByteArrayOutputStream();
	bitmap.compress(CompressFormat.PNG, 0, bos);
	return bos.toByteArray();
}

public Bitmap getBitmapfromByteArray(byte[] bitmap) {
	return BitmapFactory.decodeByteArray(bitmap , 0, bitmap.length);
}
```
Если изображение передаётся в текстовом виде через Base64-строку, то картинку можно получить:
```java
public static  Bitmap convertBase64StringToBitmap(String source) {
	byte[] rawBitmap = Base64.decode(source.getBytes(), Base64.DEFAULT);
	Bitmap bitmap = BitmapFactory.decodeByteArray(rawBitmap, 0, rawBitmap.length);
	return bitmap;
}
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

[BitmapFactory, правильное получение Bitmap](http://developer.alexanderklimov.ru/android/catshop/bitmapfactory.php)

Еще свой пример
```java
private void setCropImageView() {
        Intent intent = getIntent();
        photoUriPath = intent.getStringExtra("photoUriPath");
        origPhoto = decodeSampledBitmapFromPath(photoUriPath);  //origPhoto = BitmapFactory.decodeFile(photoUriPath);  //sometimes throws OutOfMemoryException
//        double scale = maxWidth * 1.0 / origPhoto.getWidth();
//        int height = (int)(origPhoto.getHeight() * scale);
//        Bitmap bitmap = Bitmap.createScaledBitmap(origPhoto, maxWidth, height, true);
        cropImageView.setImageBitmap(origPhoto);
    }

    private Bitmap decodeSampledBitmapFromPath(String path) {
        BitmapFactory.Options options = new BitmapFactory.Options();
        options.inJustDecodeBounds = true;
        BitmapFactory.decodeFile(path, options);
        options.inSampleSize = calculateInSampleSize(options);
        // Decode bitmap with inSampleSize set
        options.inJustDecodeBounds = false;
        Bitmap bmp = BitmapFactory.decodeFile(path, options);
        return bmp;
    }

    private int calculateInSampleSize(BitmapFactory.Options options) {
        int inSampleSize = 1;
        final int height = options.outHeight;
        final int width = options.outWidth;
        int largestSideOfBitmap = (height > width) ? height : width;
        int largestSideOfScreen = getSizeOfLargestSideOfScreen();
        if(largestSideOfBitmap > largestSideOfScreen) {
            inSampleSize = Math.round((float) largestSideOfBitmap / (float) largestSideOfScreen);
        }
        return inSampleSize;
    }

    private int getSizeOfLargestSideOfScreen() {
        DisplayMetrics display = this.getResources().getDisplayMetrics();
        int width = display.widthPixels;
        int height = display.heightPixels;
        int largestSideOfScreen = (width > height) ? width : height;
        return largestSideOfScreen;
    }
```

### Links

* [Loading Large Bitmaps Efficiently ANDROID DEVELOPERS](http://developer.android.com/training/displaying-bitmaps/load-bitmap.html)

http://developer.alexanderklimov.ru/android/catshop/bitmap.php
http://developer.alexanderklimov.ru/android/catshop/bitmapfactory.php
http://sunil-android.blogspot.ru/2013/08/out-of-memory-exception-during-decode.html

http://forum.startandroid.ru/viewtopic.php?f=32&t=1434

Если у тебя битмап, то можно вот так:
Bitmap croppedImage = Bitmap.createBitmap(sourceImage, <x coordinate of the first pixel>, <y coordinate of the first pixel>, width, height);

### Universal Image Loader library
* [UniversalImageLoader  nostra13](https://github.com/nostra13/Android-Universal-Image-Loader)

### ImageView
* [Klimov ImageView](http://developer.alexanderklimov.ru/android/views/imageview.php)

Судя по всему нет разницы устанавливать изображение через атрибут `src `или `backgraound`. Но по идее правильно через `src`.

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