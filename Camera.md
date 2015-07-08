
### Using system app
* [ Камера. Используем системное приложение](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/254-urok-131-kamera-ispolzuem-sistemnoe-prilozhenie.html)

```java
Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE); //фото
Intent intent = new Intent(MediaStore.ACTION_VIDEO_CAPTURE); //видео
```
```java
//вы можете поместить путь к файлу и туда будет сохранен результат работы камеры
intent.putExtra(MediaStore.EXTRA_OUTPUT, generateFileUri()); 
```
```java
startActivityForResult(intent, REQUEST_CODE_PHOTO_CAPTURE);
```
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if(requestCode == REQUEST_CODE_PHOTO_CAPTURE && resultCode == RESULT_OK) {

    }
}
```