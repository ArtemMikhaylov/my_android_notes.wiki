* [Работа с потоковым аудио (запись)](http://habrahabr.ru/post/137708/)
* [**Медиа. MediaPlayer – аудио/видео плеер, основные возможности**](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/236-urok-126-media-mediaplayer-audiovideo-pleer-osnovnye-vozmozhnosti.html)
* [**Managing Audio Playback** (android developers)](http://developer.android.com/training/managing-audio/index.html)

Создайте папку res/raw и положите в нее какой-нить звуковой файл *.mp3 (видимо такой путь должен быть к аудио файлам в ресурсах...)

Android maintains a separate audio stream for playing music, alarms, notifications, the incoming call ringer, system sounds, in-call volume, and DTMF tones. This is done primarily to allow users to control the volume of each stream independently.
```java
AudioManager audioManager = (AudioManager) getSystemService(AUDIO_SERVICE);
audioManager.getStreamVolume(AudioManager.STREAM_MUSIC); //получить уровень громкости указанного потока
```
```java
MediaPlayer mediaPlayer = new MediaPlayer();
public void setLooping (boolean looping) //Sets the player to be looping or non-looping
```
`MediaPlayer` умеет работать с различными источниками, это может быть: путь к файлу (на SD или в инете), адрес потока, Uri или файл из папки res/raw.
```java
public void setDataSource (String path) //can take some of strings below
String DATA_STREAM = "http://online.radiorecord.ru:8101/rr_128";
String DATA_HTTP = "http://dl.dropboxusercontent.com/u/6197740/explosion.mp3";
String DATA_SD = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MUSIC) + "/music.mp3";
```
```java

```