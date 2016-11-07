**Page navigation**
* [sample system camera capture photo display in imageview (UIL)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Camera#sample-system-camera-capture-photo-display-in-imageview)
* [Get event of camera capture photo (BroadcastReciever)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Camera#get-event-of-camera-capture-photo-broadcastreciever)

-------
* [sdk 23+ new camera features](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#camera)


### Using system app. Capture photo
* [ Startandroid. Камера. Используем системное приложение](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/254-urok-131-kamera-ispolzuem-sistemnoe-prilozhenie.html)
* [Климов, работаем с камерой](http://developer.alexanderklimov.ru/android/photocamera.php)

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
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
    private boolean photoIsGot;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...  
        if(savedInstanceState != null) {
            photoUri = savedInstanceState.getParcelable("photoUri");
            photoIsGot = savedInstanceState.getBoolean("photoIsGot", false);
//to handle recreation activity bug on galaxy s4 (watch comments below)
//so we don't loose taken picture
            if (photoUri != null && photoIsGot) {
                imageLoader.displayImage(photoUri.toString(), ivPhoto, imageOptions);     
            }
        }                 
    }

                File file = MyFileSystem.createImageFile();
                if(file != null) {
                    photoUri = Uri.fromFile(file);
                    executeSystemCameraApp();
                }

    private void executeSystemCameraApp() {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        if (intent .resolveActivity(getPackageManager()) != null) {
            intent.putExtra(MediaStore.EXTRA_OUTPUT, photoUri);
            startActivityForResult(intent, REQUEST_CODE_CAPTURE_PHOTO);
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if(requestCode == REQUEST_CODE_CAPTURE_PHOTO && resultCode == RESULT_OK) {
            photoIsGot = true;
            imageLoader.displayImage(photoUri.toString(), ivPhoto, imageOptions);
        }
    }

   @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putParcelable("photoUri", photoUri);
        outState.putBoolean("photoIsGot", photoIsGot);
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
http://stackoverflow.com/questions/10411009/activity-killed-oncreate-called-after-taking-picture-via-intent

With `android:configChanges="keyboardHidden|orientation|screenSize"` activity also will not to be recreated on orientation change (e.g. view won't be redrawed). But with code like in example above this issue handled anyway.

### Get event of camera capture photo (BroadcastReciever)
* [http://stackoverflow.com/questions/24989221/how-to-get-camera-click-event-with-the-help-of-broadcast-receiver](http://stackoverflow.com/questions/24989221/how-to-get-camera-click-event-with-the-help-of-broadcast-receiver)
Unfortunately, it works only for some applications (for example: galaxy s4 api 21  works: system camera app, google camera,  doesn't work for instagram, seek termal )
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
```xml
<receiver
            android:name=".CameraReceiver"
            android:enabled="true" >
            <intent-filter android:priority="10000">
                <action android:name="android.intent.action.CAMERA_BUTTON" />
                <action android:name="com.android.camera.NEW_PICTURE" />
                <action android:name="android.hardware.action.NEW_PICTURE" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:mimeType="image/*" />
            </intent-filter>
        </receiver>
```
```java
public class CameraReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        abortBroadcast();
        Log.d("myLogs", "New Photo Clicked");
        Cursor cursor = context.getContentResolver().query(
                intent.getData(), null, null, null, null);
        cursor.moveToFirst();
        String image_path = cursor
                .getString(cursor.getColumnIndex("_data"));
        Toast.makeText(context, "New Photo is Saved as : " + image_path,
                Toast.LENGTH_LONG).show();
    }
}
```