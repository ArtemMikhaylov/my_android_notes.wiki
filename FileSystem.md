**Page navigation**
* [Generate file (to save photo for example)](https://github.com/ArtemMikhaylov/my_android_notes/wiki/FileSystem#generate-file-to-save-photo-for-example)
* [FileObserver](https://github.com/ArtemMikhaylov/my_android_notes/wiki/FileSystem#fileobserver)
* [Autobackup](https://github.com/ArtemMikhaylov/my_android_notes/wiki/FileSystem#autobackup)
* [Install application location](https://github.com/ArtemMikhaylov/my_android_notes/wiki/FileSystem#install-app-location)

**References**
* [Хранение данных. Работа с файлами. (Startandroid)](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/138-urok-75-hranenie-dannyh-rabota-s-fajlami.html)
* [Форум startandroid, 1-ые посты - good manual](http://forum.startandroid.ru/viewtopic.php?f=26&t=860)
* [Klimov Файловая система для приложения](http://developer.alexanderklimov.ru/android/filesystem.php)
* [Klimov Файловый менеджер](http://developer.alexanderklimov.ru/android/fileexplorer.php)
* [Klimov SD-карта](http://developer.alexanderklimov.ru/android/sdcard.php)

* [Получение пути к карте памяти SD Card на Android](http://habrahabr.ru/post/254813/)




Во-первых файл в Java можно сохранить либо с помощью сериализации(если он будет использоваться только в данной программе), либо в каком-либо формате, если он будет использоваться вне данной программы. (см dropbox java)

Во-вторых в android, файл можно сохранить либо на SD-карту, либо во внутреннюю память. 


### Cache and files for app
Кэш пользовательских приложений хранится на внутреннем накопителе или на карте памяти. Для него выделена отдельная папка – Android. В ней имеется еще две папки — /data и /obb. 

Дело в том, что данные приложений бывают двух типов – с разделением по отдельным файлам и с упаковкой в своеобразный архив. Пофайловые хранятся в /data. Архивированные – упаковка осуществляется в специальный формат .obb – в папке /obb.


разрешение работать с файлами на SD карте
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
Starting in API level 19, this permission is not required to read/write files in your application-specific directories returned by getExternalFilesDir(String) and getExternalCacheDir().

Проверяем доступность SD карты
```java
   public static boolean isSDCardAvailable() {
        String state = Environment.getExternalStorageState();
        if (Environment.MEDIA_MOUNTED.equals(state) || Environment.MEDIA_MOUNTED_READ_ONLY.equals(state)) {
            return true;
        }
        return false;
    }

    public static boolean isSDCardWritable() {
        String state = Environment.getExternalStorageState();
        if (Environment.MEDIA_MOUNTED.equals(state)) {
            return true;
        }
        return false;

    }
```

* [Using Android’s external storage effectively and judiciously](http://mbcdev.com/2013/04/13/using-androids-external-storage-effectively-and-judiciously/)
* [Android developers: adoptable storage](https://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#adoptable-storage)

Don’t pollute the external memory. unless we have a good reason to do so. 

The SDK gives us two methods that we can use:

* For normal files use `Context.getExternalFilesDir(String type)`
* For cache files use `Context.getExternalCacheDir()`

For exemple
```java
* @param type The type of files directory to return. May be {@code null}
     *            for the root of the files directory or one of the following
     *            constants for a subdirectory:
     *            {@link android.os.Environment#DIRECTORY_MUSIC},
     *            {@link android.os.Environment#DIRECTORY_PODCASTS},
     *            {@link android.os.Environment#DIRECTORY_RINGTONES},
     *            {@link android.os.Environment#DIRECTORY_ALARMS},
     *            {@link android.os.Environment#DIRECTORY_NOTIFICATIONS},
     *            {@link android.os.Environment#DIRECTORY_PICTURES}, or
     *            {@link android.os.Environment#DIRECTORY_MOVIES}.

getExternalFilesDir(Environment.DIRECTORY_DCIM) 
// /storage/emulated/0/Android/data/com.yourapp.package/files/DCIM

getExternalCacheDir()
// /storage/emulated/0/Android/data/com.yourapp.package/cache
```

**All examples below should be reconsidered according this point**

### Generate file (to save photo for example)
```java
    public static File createImageFile() {
        if(isSDCardAvailable() && isSDCardWritable()) {
            File file = new File(getImgDirectory().getPath() + "/" + "photo_" +
                    + System.currentTimeMillis() + ".jpg");
            return file;
        }
        return null;
    }

    private static File getImgDirectory() {
        File directory = new File(Environment.getExternalStorageDirectory(), "Hemdal/img");
        if (!directory.exists()) directory.mkdirs();
        return directory;
    }
```

### File System other samples
```java
// if working with Uri:  deleteFile(uri.getPath());
    public static void deleteFile(String filePath) {
        File file = new File(filePath);
        if (isSDCardAvailable() && isSDCardWritable()) {
            if (file.exists()) {
                file.delete();
            }
        }
    }
```

### FileObserver
http://stackoverflow.com/questions/4571461/broadcast-receiver-wont-receive-camera-event

//onEvent выполняется в побочном потоке !!!  
```java
FileObserver observer = new FileObserver(android.os.Environment.getExternalStorageDirectory().toString() + "/DCIM/100MEDIA") { // set up a file observer to watch this directory on sd card
            @Override
        public void onEvent(int event, String file) {
            if(event == FileObserver.CREATE && !file.equals(".probe")){ // check if its a "create" and not equal to .probe because thats created every time camera is launched
                Log.d(TAG, "File created [" + android.os.Environment.getExternalStorageDirectory().toString() + "/DCIM/100MEDIA/" + file + "]");
                fileSaved = "New photo Saved: " + file;
            }
        }
    };
    observer.startWatching(); // start the observer
```

### File System Basic
* [Способы хранения данных в Android (SharedPref, SQLite, File System: простые примеры)](http://habrahabr.ru/post/245417/) - взято отсюда


Файловая система. Можно использовать для кэширования данных из сети. URL преобразуется в имя файла
```java
String filename = URLEncoder.encode(url, «UTF-8»);
```
Проверка доступа к внешнему или внутреннему хранилищу данных и создание папки:
```java
public FileCache(Context context){
    if (android.os.Environment.getExternalStorageState().equals(android.os.Environment.MEDIA_MOUNTED))
        cacheDir=new File(android.os.Environment.getExternalStorageDirectory(),"weatherforecast");
    else
        cacheDir=context.getCacheDir();
     if(!cacheDir.exists())
        cacheDir.mkdirs();
}
```
Сохранение данных на диске по имени файла:
```java
public void putFileData(String filename, String data){
    try{
    		// Create file 
    		File f = new File(cacheDir, filename);
    		FileWriter fstream = new FileWriter(f);
    		BufferedWriter out = new BufferedWriter(fstream);
    		out.write(data);
    		//Close the output stream
    		 out.close();
    }catch (Exception e){//Catch exception if any
  		System.err.println("Error: " + e.getMessage());
    }
}
```
Чтение данных с диска по имени файла. Обратите внимание что для «склеивания» строк используется StringBuilder:
```java
public String getFileData(String filename){
    String line = new String();
    StringBuilder text = new StringBuilder();
    try{
        // Create file 
        File f = new File(cacheDir, filename);
        FileReader fstream = new FileReader(f);
        BufferedReader in = new BufferedReader(fstream);
        while ((line = in.readLine()) != null) {
            text.append(line);
            text.append('\n');
            }
  		in.close();
  	}catch (Exception e){//Catch exception if any
  		System.err.println("Error: " + e.getMessage());
  	}
    return text.toString();
}
```


Дополнение: сериализуемые объекты (например ArrayList с данными) удобно скидывать/считывать в бинарном формате
```java
public static boolean writeObject(String filename, Context context, Object o) {
        boolean success = false;
        try {
            FileOutputStream fos = context.openFileOutput(filename, Context.MODE_PRIVATE);
            ObjectOutputStream os = new ObjectOutputStream(fos);
            os.writeObject(o);
            fos.flush();
            os.close();
            success = true;
        } catch (Exception e) {
            e.printStackTrace();
        }
        return success;
    }

    public static Object readObject(String filename, Context context) {
        Object t = null;
        try {
            FileInputStream fis = context.openFileInput(filename);
            ObjectInputStream os = new ObjectInputStream(fis);
            t = (Object) os.readObject();
            os.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return t;
    }
```

### Autobackup
* [Data Backup](http://developer.android.com/intl/ru/guide/topics/data/backup.html)

sdk = 23+  
* [Android developers: Configuring Auto Backup for Apps](https://developer.android.com/intl/ru/training/backup/autosyncapi.html)
* [хабр](http://habrahabr.ru/post/269471/)

Теперь Android приложения каждую ночь, пока девайс на зарядке, будут сливать в пользовательский Drive все настройки. Вернее, те которые мы разрешим. 

По дефолту бэкапятся все папки нашего приложения и все SharedPreferences. Не сохраняются лишь:
— пути на SD карте, не находящиеся в android/data/...
— getCacheDir() 
— getCodeCacheDir() 
— getNoBackupFilesDir()

Последняя папочка специально для этого как раз и создана. 

Чтобы предотвратить часть файлов от бекапа пишем вот такую xml, где перечисляем все данные, которые не желаем пускать в бекап:
```xml
android:fullBackupContent="@xml/mybackupscheme"><full-backup-content>

  <exclude domain=
  ["file" | "database" | "sharedpref"| "external" | "root"] path="string”>

</full-backup-content>
```
Чтобы определить наоборот лишь те файлы, которые хотим пустить в облако:
```xml
<android:fullBackupContent="@xml/mybackupscheme"><full-backup-content>

  <include domain=
  ["file" | "database" | "sharedpref"| "external" | "root"] path="string”>

</full-backup-content>
```

Если в бекап таки ушли ненужные для восстановления данные, мы можем сделать вот такую хитрость: в классе наследнике Application переопределить метод `onRestoreFinished()` и в нем удалить нежелательно восстановленные записи.

### Install app location
* https://developer.android.com/guide/topics/data/install-location.html

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    android:installLocation="preferExternal"  //по возможности на sd card, "auto"- по ситуации 
    ... >
```
Если приложение на sd карте, то 
*  оно никогда не получает BOOT_COMPLETED msg , соответственно например не возможно переустановить будильники или сервис. 

В документации тем ни менее есть запись, сбивающая с толку, и заставляющая поверить что замена BOOT_COMPLETED для приложений установленных на SD карту есть: 

Your running Service will be killed and will not be restarted when external storage is remounted. You can, however, register for the ACTION_EXTERNAL_APPLICATIONS_AVAILABLE broadcast Intent, which will notify your application when applications installed on external storage have become available to the system again. At which time, you can restart your Service.  

и казалось бы, что в таком случае при должном усилии можно обеспечить приемлемое поведение приложения, НО на практике оказалось что это сообщение никогда не приходит (или почти никогда), так же не приходит сообщение android.intent.action.MEDIA_MOUNTED

Так что если приложение использует что-то из списка ниже, то придется отказаться от идеи переноса на sd карту (либо в крайнем случае придется писать еще одну apk, которая будет все эти моменты обрабатывать) 

Данная проблема так же освещена на stackoverflow:
* http://stackoverflow.com/questions/5741987/android-how-to-start-an-application-on-the-sdcard-after-boot 
* http://stackoverflow.com/questions/6391763/android-installlocation-and-boot-completed

после удаления карты или еще по какой то причине ее недоступности
*  перестает работать (процесс убивается)
*  все будильники удаляются 
* авторизация через accaunt manager пропадает

и другое, подробнее в каких случаях не стоит позволять переносить приложение на sd карту по ссылке https://developer.android.com/guide/topics/data/install-location.html#ShouldNot

Check if app installed on sd card [stackoverflow](http://stackoverflow.com/questions/5814474/how-can-i-find-out-if-my-app-is-installed-on-sd-card)
```java
public static boolean isAppInstalledOnSdCard(Context context) {
        PackageManager pm = context.getPackageManager();
        try {
            PackageInfo pi = pm.getPackageInfo(context.getPackageName(), 0);
            ApplicationInfo ai = pi.applicationInfo;
            return (ai.flags & ApplicationInfo.FLAG_EXTERNAL_STORAGE) == ApplicationInfo.FLAG_EXTERNAL_STORAGE;
        } catch (PackageManager.NameNotFoundException e) {
            // ignore
        }
        return false;
    }
```