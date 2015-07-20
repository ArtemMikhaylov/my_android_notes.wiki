**Page navigation**
* [sample system camera capture photo display in imageview (UIL)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Camera#sample-system-camera-capture-photo-display-in-imageview)


### Using system app. Capture photo
* [ Startandroid. Камера. Используем системное приложение](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/254-urok-131-kamera-ispolzuem-sistemnoe-prilozhenie.html)
* [Климов, работаем с камерой](http://developer.alexanderklimov.ru/android/photocamera.php)

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="ANDROID.PERMISSION.READ_EXTERNAL_STORAGE" /> //если будем читать с дирректории
```
```xml
<uses-feature android:name="android.hardware.camera" android:required="true"/>  //приложение в маркете будет видно только устройствам с камерой
```

**Без указания директории сохранения** 
```java
Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE); 
startActivityForResult(intent, REQUEST_CODE_PHOTO_CAPTURE);
```
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if(requestCode == REQUEST_CODE_PHOTO_CAPTURE && resultCode == RESULT_OK) {
        // возвращает место сохранения фото
        data.getData() // content://media/external/images/media/5827  
        //получаем миниатюру изображения  
        Bitmap thumbnailBitmap = (Bitmap) data.getExtras().get("data");
        mImageView.setImageBitmap(thumbnailBitmap);
    }
}
```
**Attention** Ввиду того, что startandroid пишет, что у него фото без явного указания директории не сохранилось вовсе никуда. А у меня setImageBitmap вообще не отрабатывает. А UIL для отображения все равно требует дирректорию (а не Bitmap), то надежнее и удобнее использовать явное указание дирректории:

**С указанием явной дирректории**
```java
//туда будет сохранен результат работы камеры (полноразмерное изображение)
intent.putExtra(MediaStore.EXTRA_OUTPUT, Uri.fromFile(MyFileSystem.createImageFile())); 
```
**Attention!** в метод onActivityResult() не будет передана миниатюра, Intent data == null

See Also:  [generate file to save photo](https://github.com/ArtemMikhaylov/my_android_notes/wiki/FileSystem#generate-file-to-save-photo-for-example)

### Using system app. Capture Video
```java
Intent intent = new Intent(MediaStore.ACTION_VIDEO_CAPTURE); 
```
Остальное так же как с фото. Как пишет Startandroid, вне зависимости от того, указываем мы дирректорию или нет, в `onActivityResult` возвращается `Intent data`. и `data.getData()` содержит путь к видео. (Пожалуй лучше все таки не полагаться на intent, а испльзовать явное указание дирректории).

### Sample system camera, capture photo, display in imageView
See also:  [sample uil with displayOptions](https://github.com/ArtemMikhaylov/my_android_notes/wiki/UIL,-Picasso#sample-using-displayoptions)

**Attention** Для отображения в UIL требуется полны URI (with shema) `file:///storage/emulated/0/Hemdal/img/photo_1436457564616.jpg` получается из `uri.toString()` .  В то время как File работает только с path `/storage/emulated/0/Hemdal/img/photo_1436457564616.jpg` получается из `uri.getPath()`
```java
    public static final int REQUEST_CODE_CAPTURE_PHOTO = 1;
    private Uri photoUri;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...  
       //sometimes activity destroys when camera working
       //then activity creates, first onCreate works, we restore photoUri
       //then onActivityResult works, in which we display photo
        if(savedInstanceState != null) {
            photoUri = savedInstanceState.getParcelable("photoUri");
        }                 
    }

                File file = MyFileSystem.createImageFile();
                if(file != null) {
                    photoUri = Uri.fromFile(file);
                    executeSystemCameraApp();
                }

    private void executeSystemCameraApp() {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        intent.putExtra(MediaStore.EXTRA_OUTPUT, photoUri);
        startActivityForResult(intent, REQUEST_CODE_CAPTURE_PHOTO);
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if(requestCode == REQUEST_CODE_CAPTURE_PHOTO && resultCode == RESULT_OK) {
            imageLoader.displayImage(photoUri.toString(), ivPhoto, imageOptions);
        }
    }

   @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        Log.d(LOG_TAG, "onSaveInstanceState");
        outState.putParcelable("photoUri", photoUri);
    }
``` 
**Attention Bug**  sometimes, after onActivityResult is done, activity recreates.  (Galaxy S4). 
That was my activity in manifest
```xml
<activity android:name=".gui.activities.MyActivity"
            android:configChanges="keyboardHidden|orientation"
            android:screenOrientation="portrait"/>
```
Solution: add to configChanges  screenSize
```xml
<activity android:name=".gui.activities.MyActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:screenOrientation="portrait"/>
```
