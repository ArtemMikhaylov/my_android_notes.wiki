**Page navigation**
* [MediaPlayer](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#mediaplayer)
* [Get all exist media files in System](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#get-all-exist-media-files-in-system)
* [SoundPool](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#soundpool)
* [AudioFocus](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#audio-focus)
* [MediaRecorder](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#mediarecorder)
* [AudioRecorder](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#audiorecorder)

**Links**
* [Работа с потоковым аудио (запись)](http://habrahabr.ru/post/137708/)
* [**Managing Audio Playback** (android developers)](http://developer.android.com/training/managing-audio/index.html)
* [Supported Media Formats (android developers)](http://developer.android.com/guide/appendix/media-formats.html)
* [Работа со звуком и библиотека SuperPowered](http://habrahabr.ru/post/246491/)
* [Хабр Не используйте MediaPlayer и MediaMetadataRetriever в Android](http://habrahabr.ru/post/249051/)
* [Как я писал клиент PeerJS(WebRTC) под Android (видеосвязь, сокеты)](http://habrahabr.ru/post/247079/)
* [Android MediaPlayer. Расширяем возможности с помощью прокси (нет поддержки rtsp судя по всему)](http://habrahabr.ru/post/241858/)
* [open source плеер Vanilla Music](http://habrahabr.ru/post/268923/)
* [Хабр: Запись и обработка видео на Android](http://habrahabr.ru/post/272705/)

------
* [sdk 23+ new audio features](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#audio)
* [sdk 23+ new video features](http://developer.android.com/intl/ru/about/versions/marshmallow/android-6.0.html#video)


### Media app architecture 

[Media app architecture overview](https://developer.android.com/guide/topics/media-apps/media-apps-overview), Android developers

The Android framework defines two classes, a **media session** and a **media controller**

[Understanding MediaSession](https://medium.com/androiddevelopers/understanding-mediasession-part-1-3-e4d2725f18e4), Medium, Sep 3, 2017

**Note:** If you don’t need your content to be browsed by Android Auto, or other apps outside of your app’s UI, then you are safe to remove MediaBrowserService in your Service (and MediaBrowser in your client code). In this case, just by using MediaSession, you are getting all the benefits of allowing other apps to control playback and report state changes, without the ability to browse content in your app from outside your app’s UI. [(Reference)](https://medium.com/androiddevelopers/understanding-mediasession-part-4-4-dcc77c535f99)

### MediaPlayer

See Also: Недавно Google представил ExoPlayer — фреймворк для работы с медиафайлами. Для аудио в нем есть три уровня:

MediaExtractor — занимается сетью, буферизацией и разделением.
MediaCodec — распаковка медиа.
AudioTrack — выведение.

* [**Медиа. MediaPlayer – аудио/видео плеер, основные возможности**](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/236-urok-126-media-mediaplayer-audiovideo-pleer-osnovnye-vozmozhnosti.html)

простой пример:
```java
mediaPlayer = new MediaPlayer();
mediaPlayer.setDataSource(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MUSIC) + "/music.mp3";);
mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);
mediaPlayer.prepare();
mediaPlayer.start();
```
Далее подробнее:

Создайте папку res/raw и положите в нее какой-нить звуковой файл *.mp3 (видимо такой путь должен быть к аудио файлам в ресурсах...)

Android maintains a separate audio stream for playing music, alarms, notifications, the incoming call ringer, system sounds, in-call volume, and DTMF tones. This is done primarily to allow users to control the volume of each stream independently.
```java
AudioManager audioManager = (AudioManager) getSystemService(AUDIO_SERVICE);
audioManager.getStreamVolume(AudioManager.STREAM_MUSIC); //получить уровень громкости указанного потока
```
```java
MediaPlayer mediaPlayer = new MediaPlayer();
mediaPlayer.setDataSource(DATA_HTTP); //задаем источник данных для проигрывания
mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC); //задаем аудио-поток для проигрывания
```
`MediaPlayer` умеет работать с различными источниками, это может быть: путь к файлу (на SD или в инете), адрес потока, Uri или файл из папки res/raw.
```java
public void setDataSource (String path) //can take some of strings below
String DATA_STREAM = "http://online.radiorecord.ru:8101/rr_128";
String DATA_HTTP = "http://dl.dropboxusercontent.com/u/6197740/explosion.mp3";
String DATA_SD = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MUSIC) + "/music.mp3";
```
```java
public void setDataSource (Context context, Uri uri) 
Uri DATA_URI = ContentUris.withAppendedId(android.provider.MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, 13359);
```
```java
mediaPlayer = MediaPlayer.create(this, R.raw.explosion); //enstead setDataSource if using файл из папки res/raw.
//К/т в данном методе уже выполнен метод prepear(). Поэтому можно сразу стартовать плеер
```
`prepare `или `prepareAsync `(в паре с `OnPreparedListener`). Эти методы подготавливают плеер к проигрыванию. И, как понятно из названия, prepareAsync делает это асинхронно, и, когда все сделает, сообщит об этом слушателю из метода `setOnPreparedListener`. А метод prepare работает синхронно. Соотвественно, если хотим прослушать файл из инета, то используем `prepareAsync`
```java
mediaPlayer.prepare();
```
```java
mediaPlayer.setOnPreparedListener(new MediaPlayer.OnPreparedListener() {
                @Override
                public void onPrepared(MediaPlayer mp) {
                    
                }
            });
mediaPlayer.prepareAsync()
```
```java
mediaPlayer.setOnCompletionListener(new MediaPlayer.OnCompletionListener() {
                @Override
                public void onCompletion(MediaPlayer mp) {
                    //получит уведомление, когда проигрывание закончится.
                }
            });
```
Другие методы MediaPlayer:
```java
public void setLooping (boolean looping) //Sets the player to be looping or non-looping
public void pause () //Pauses playback. Call start() to resume
public void start () //Starts or resumes playback
public void stop ()  //Stops playback after playback has been stopped or paused.
public void seekTo (int msec) //Seeks to specified time position
public int getCurrentPosition ()  //the current position in milliseconds
public int getDuration () //duration in milliseconds, if no duration is available (for example, if streaming live content), -1 is returned.
public boolean isLooping ()  //true if the MediaPlayer is currently looping, false otherwise
public int getStreamVolume (int streamType) //Returns the current volume index for a particular stream
//сбрасывает плеер в начальное состояние, после него необходимо снова вызвать setDataSource
// и prepare. Похож на onRelease, но позволяет продолжить работу с этим же объектом
public void reset () 
//устанавливает слушателя буферизации проигрываемого потока. По идее слушатель будет получать процент 
//буферизации, но у меня оно как-то странно работает - показывает или 0 или 100.
public void setOnBufferingUpdateListener (MediaPlayer.OnBufferingUpdateListener listener)
//устанавливает слушателя для получения ошибок.
public void setOnErrorListener (MediaPlayer.OnErrorListener listener)
//позволяет ставить стандартную (PowerManager.WakeLock) блокировку на время проигрывания, указав тип блокировки
public void setWakeMode (Context context, int mode)
```
В методе onDestroy обязательно освобождаем ресурсы проигрывателя.
```java
public void release () //его рекомендуется вызывать когда вы закончили работу с плеером
```
Некоторые методы связанные с проигрыванием видео
```java
//позволяет указать плееру, куда выводить изображение. Размещаете на экране компонент SurfaceView 
//(вкладка Advanced), вызываете его метод getHolder и полученный объект передаете в setDisplay. 
//Плеер выведет изображение на этот компонент.
public void setDisplay (SurfaceHolder sh) 
public int getVideoHeight () //Returns the height of the video
public int getVideoWidth () //Returns the width of the video.
```
### Get all exist media files in System
```java
ContentResolver contentResolver = getContentResolver();
    Uri uri = android.provider.MediaStore.Audio.Media.EXTERNAL_CONTENT_URI;
    Cursor cursor = contentResolver.query(uri, null, null, null, null);
    if (cursor == null) {
      // query failed, handle error.
    } else if (!cursor.moveToFirst()) {
      // no media on the device
    } else {
      int titleColumn = cursor
          .getColumnIndex(android.provider.MediaStore.Audio.Media.TITLE);
      int idColumn = cursor
          .getColumnIndex(android.provider.MediaStore.Audio.Media._ID);
      do {
        long thisId = cursor.getLong(idColumn);
        String thisTitle = cursor.getString(titleColumn);
        // ...process entry...
      } while (cursor.moveToNext());
    }
```
### SoundPool
* [SoundPool](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/239-urok-127-media-soundpool.html)

 SoundPool же подходит для случая, когда вам необходимо многократное воспроизведение небольших файлов. Самый простой пример – игры. Когда есть короткий звук какого-либо действия (прыжка, выстрела и т.п.) и этот звук достаточно часто необходимо воспроизводить. SoundPool один раз загружает этот звук в память и оттуда его воспроизводит, что, конечно, неплохо в плане производительности.

* У SoundPool нет колбэка о завершении проигрывания звука !!!

Поместим explosion.ogg в папку assets, а shot.ogg в папку res/raw

Как то так начиная с api 21 (не знаю, есть ли в support library)
```java
AudioAttributes audioAttributes = new AudioAttributes.Builder()
                .setLegacyStreamType(AudioManager.STREAM_MUSIC)
                .build();

SoundPool soundPool = new SoundPool.Builder()
                .setMaxStreams(5)
                .setAudioAttributes(audioAttributes)
                .build();
```
А раньше так:
```java
SoundPool soundPool = new SoundPool(MAX_STREAMS, AudioManager.STREAM_MUSIC, 0);
//MAX_STREAMS - максимальное кол-во одновременно воспроизводимых файлов
//AudioManager.STREAM_MUSIC - аудио-поток, который будет использоваться
//0 - некий параметр качества, который пока что игнорируется системой. Рекомендуется передавать туда 0
```
```java
//Загрузка аудио-файлов происходит асинхронно, и по ее окончании срабатывает метод onLoadComplete
soundPool.setOnLoadCompleteListener(new SoundPool.OnLoadCompleteListener() {
            @Override
            public void onLoadComplete(SoundPool soundPool, int sampleId, int status) {
//SoundPool, ID файла (тот же, что и load возвращал) и статус (0, если успешно)
            }
        });
//Метод load возвращает нам ID загруженного файла. Используя этот ID, мы будем проигрывать файл.
//3-ий парам - Приоритет пока что также игнорируется системой, рекомендуется передавать туда 1.
int shotSoundId = soundPool.load(this, R.raw.shot, 1); //есть много реализаций 
try {
//1-ый парам - AssetFileDescriptor можно получить, используя метод openFd класса AssetManager, указав имя файла
      soundIdExplosion = soundPool.load(getAssets().openFd("explosion.ogg"), 1); 
} catch (IOException e) {
      e.printStackTrace();
}

//Метод `play ` возвращает ID потока, используемого для проигрывания файла. Этот ID можно использовать для 
//дальнейшего изменения настроек в процессе проигрывания файла, а также для паузы.
soundPool.play(soundIdShot, 1, 1, 0, 0, 1);
//ID файла. Тот самый, который мы получили от метода load.
//1 - громкость левого канала (от 0.0 до 1.0)
//1 - громкость правого канала (от 0.0 до 1.0)
//0 -приоритет. используется, когда кол-во звуков, которое необходимо воспроизводить в данный момент, превышает максимально допустимое кол-во
//0 - количество повторов. Т.е. файл будет воспроизведен один раз точно + то количество раз, которое вы здесь укажете
//1 - скорость воспроизведения. Можно задать от половины нормальной скорости до двойной (0.5 - 2).
sp.pause(streamIDShot);
sp.resume(streamIDShot);
sp.autoPause();  //ставим на паузу все звуки
sp.autoResume();
```
Пока звук воспроизводится, вы можете повлиять на его характеристики, которые были заданы в методе play. На вход методам идет ID потока (который вернул play) и необходимое вам значение параметра.
```java
public final void setVolume (int streamID, float leftVolume, float rightVolume)
public final void setPriority (int streamID, int priority)
public final void setLoop (int streamID, int loop)
public final void setRate (int streamID, float rate)
```
```java
public final boolean unload (int soundID) //выгрузит указанный звук из памяти. На вход требует ID звука, который возвращал метод load.
public final void release () //освобождает все ресурсы SoundPool, более он не сможет быть используемым и ссылку на него необходимо об-null-ить
```
### Audio Focus
* [Audio Focus](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/240-urok-128-media-audio-focus.html)

Сообщения от системы к приложениям о том, что фокус потерян/восстановлен являются просто уведомительными. И разработчик приложения сам решает, как он будет это обрабатывать: проигнорит, убавит звук или приостановит воспроизведение. Аудио фокус для приложения нужно запрашивать самим (я так понял) с помощью следующего метода.
```java
int requestResult = audioManager.requestAudioFocus(afListenerMusic,
                       AudioManager.STREAM_MUSIC, AudioManager.AUDIOFOCUS_GAIN);
```
```java
public int requestAudioFocus (AudioManager.OnAudioFocusChangeListener l, int streamType, int durationHint)
//durationHint -  насколько долго приложение собирается воспроизводить свой звук и 
//насколько важно, чтобы другое приложение при этом замолчал:
AUDIOFOCUS_GAIN // - приложение дает понять, что оно собирается долго воспроизводить свой звук, 
               //и текущее воспроизведение должно приостановиться на это время
AUDIOFOCUS_GAIN_TRANSIENT //- воспроизведение будет коротким, и текущее воспроизведение должно
                          // приостановиться на это время
AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK //-воспроизведение будет коротким, но текущее воспроизведение 
                                    //может просто на это время убавить звук и продолжать играть
//Метод requestAudioFocus возвращает статус:
AUDIOFOCUS_REQUEST_FAILED //= 0 – фокус не получен
AUDIOFOCUS_REQUEST_GRANTED //= 1 – фокус получен
```

```java
AudioManager.OnAudioFocusChangeListener onAudioFocusChangeListener = new AudioManager.OnAudioFocusChangeListener() {
            @Override //получает на вход статус фокуса этого приложения.
            public void onAudioFocusChange(int focusChange) {
AUDIOFOCUS_LOSS //фокус потерян в результате того, что другое приложение запросило фокус AUDIOFOCUS_GAIN.
AUDIOFOCUS_LOSS_TRANSIENT //фокус потерян в результате того, что другое приложение запросило фокус AUDIOFOCUS_GAIN_TRANSIENT
AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK //фокус потерян в результате того, что другое приложение запросило фокус 
//AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK. Нам дают понять, что другое приложение собирается воспроизводить что-то 
//небольшое, и мы можем просто убавить звук, не приостанавливая воспроизведение   
AUDIOFOCUS_GAIN //– другое приложение закончило воспроизведение, звук снова наш               
            }
        };
```
```java
//сообщаем системе, что больше не претендуем на аудио-фокус. 
//На вход методу передаем того же слушателя, который давали при запросе фокуса.
public int abandonAudioFocus (AudioManager.OnAudioFocusChangeListener l)
```

### MediaRecorder
* [**Медиа. Запись звука с помощью MediaRecorder**](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/244-urok-129-media-zapis-zvuka-s-pomoschju-mediarecorder.html)
* [**MediaRecorder** (android developers)](http://developer.android.com/reference/android/media/MediaRecorder.html)

В манифесте необходимо прописать права на запись звука и работу с SD:
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO"></uses-permission>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"></uses-permission>
```

Если вкратце, то кодек – это способ сжатия данных. А под форматом, я так понимаю, здесь подразумевается контейнер, т.е. способ хранения. Я не буду углубляться в эти вопросы, т.к. не являюсь специалистом. В инете сейчас очень много статей на эту тему.

В хелпе есть пример, в котором используется кодек AMR-NB и формат 3GPP. Их я и буду использовать в своем примере.

```java
//задаем имя файла, куда будет записываться звук
String fileName = Environment.getExternalStorageDirectory() + "/record.3gpp";
```
```java
mediaRecorder = new MediaRecorder();
```
Указываем [источник звука](http://developer.android.com/reference/android/media/MediaRecorder.AudioSource.html)
```java
mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC); 
MIC //- микрофон
VOICE_CALL //- звук при голосовом разговоре по телефону
VOICE_DOWNLINK //- только входящая часть VOICE_CALL
VOICE_UPLINK //- только исходящая часть VOICE_CALL
CAMCORDER //- микрофон, связанный с веб-камерой
VOICE_RECOGNITION //- с микрофона будет записываться исходный аудио поток без преобразований, чтобы получить максимальное качество. Используется для распознавания речи
VOICE_COMMUNICATION //– аудио поток с микрофона будет "заточен" под VoIP
//Если три последних варианта не поддерживаются текущим устройством, то будет использован микрофон по умолчанию.
```
Устанавливаем [формат](http://developer.android.com/reference/android/media/MediaRecorder.OutputFormat.html)
```java
mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
```
Указываем [кодек для сжатия аудио](http://developer.android.com/reference/android/media/MediaRecorder.AudioEncoder.html)
```java
mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
```
```java
mediaRecorder.setOutputFile(fileName); //Указываем имя файла, в который будет вести запись.
mediaRecorder.prepare(); //подготовит рекордер к записи
mediaRecorder.start(); //стартуем запись
```
```java
//После этого метода необходимо заново настроить рекордер, если вы снова хотите его использовать.
mediaRecorder.stop();
```
```java
private void releaseRecorder() {
    if (mediaRecorder != null) {
      mediaRecorder.release();
      mediaRecorder = null;
    }
}
```
Еще методы:
```java
//сбрасывает все настройки рекордера и после него необходимо заново указывать источник. 
//формат, кодек, файл. Но объект новый создавать необязательно.
mediaRecorder.reset();
// можно задать режим записи 1 (моно) или 2 (стерео)
public void setAudioChannels (int numChannels) 
//задает битрейт. вкратце, то битрейт – это насколько качественно пишется звук
public void setAudioEncodingBitRate (int bitRate)
//сэмплрейт – как часто считываются данные с микрофона.
public void setAudioSamplingRate (int samplingRate)
//позволяет указать максимальную длительность записи. По достижении этого времени (в мсек), 
//запись остановится, а слушатель, указанный в MediaRecorder.OnInfoListener, 
//получит код what =  MEDIA_RECORDER_INFO_MAX_DURATION_REACHED.
public void setMaxDuration (int max_duration_ms)
// позволяет указать максимальный размер файла. По достижении указанного размера (в байтах), 
//запись остановится, а слушатель, указанный в MediaRecorder.OnInfoListener, 
//получит код what =  MEDIA_RECORDER_INFO_MAX_FILESIZE_REACHED
public void setMaxFileSize (long max_filesize_bytes)
```
Разумеется, эти методы надо вызывать перед вызовом `prepare`

### AudioRecorder
* [Медиа. Запись звука с помощью AudioRecorder](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/247-urok-130-media-zapis-zvuka-s-pomoschju-audiorecorder.html)
* [AudioRecorder (android developers)](http://developer.android.com/reference/android/media/AudioRecord.html)

 AudioRecorder не пишет данные, а позволяет нам их получать в приложении. Когда мы стартуем запись,  AudioRecorder начинает получать данные с микрофона и хранит их у себя во внутреннем буфере. Мы можем при создании AudioRecorder указать желаемый размер этого буфера и далее запрашивать из него данные методом read. 

Т.е. AudioRecorder будет полезен, если вы хотите как-то обработать данные перед записью в файл или, если вы хотите отправлять данные не в файл, а куда-либо еще.

```java
void createAudioRecorder() {
    int sampleRate = 8000; //
    int channelConfig = AudioFormat.CHANNEL_IN_MONO; //режим каналов моно/стерео
    int audioFormat = AudioFormat.ENCODING_PCM_16BIT; //Формат аудио – 16 бит
//исходя из переданных ему на вход данных о формате аудио, возвращает минимально-возможный 
//размер буфера, с которым сможет работать AudioRecorder
    int minInternalBufferSize = AudioRecord.getMinBufferSize(sampleRate, channelConfig, audioFormat);
// Такой размер буфера поместим в AudioRecord
    int internalBufferSize = minInternalBufferSize * 4;
    audioRecord = new AudioRecord(MediaRecorder.AudioSource.MIC,
        sampleRate, channelConfig, audioFormat, internalBufferSize);
}
```
```java
audioRecord.getState()  // STATE_INITIALIZED и STATE_UNINITIALIZED //готов и не готов к работе
//RECORDSTATE_RECORDING (запись идет) и RECORDSTATE_STOPPED (запись остановлена)
public int getRecordingState ()
audioRecord.startRecording(); //стартуем запись
```
Мы создаем свой буфер размером myBufferSize и читаем в него данные методом read
```java
int myBufferSize = 8192;
byte[] myBuffer = new byte[myBufferSize];
readCount = audioRecord.read(myBuffer, 0, myBufferSize);
//public int read (byte[] audioData, int offsetInBytes, int sizeInBytes)
// audioData - массив (в который будут помещены данные),
//offsetInBytes - отступ (если вам надо прочесть данные не сначала, а с какой-то позиции)
//sizeInBytes - размер порции получаемых данных
//возвращает число байт, которые он нам отдал
```
У метода read есть и другие реализации. 
```java
audioRecord.stop();  //останавливаем запись
audioRecord.release(); //освобождаем ресурсы, занятые AudioRecord
```
Полную реализацию, а так же сколько байт занимает секунда звука(связь между время, сэмплрейт, формат, каналы, байты) смотри [здесь](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/247-urok-130-media-zapis-zvuka-s-pomoschju-audiorecorder.html)

### AudioRecorder and frame listening
Когда AudioRecorder отдает нам данные, он ведет подсчет отданных фреймов. Фрейм – это единица записи звука. Сколько байт занимает один фрейм? Это мы уже считали чуть раньше – формат * режим каналов. Т.е. если мы пишем звук в формате 16 бит/моно, то фрейм займет 16 * 1 = 16 бит = 2 байта.
```java
//устанавливает кол-во фреймов для срабатывания onPeriodicNotification
audioRecord.setPositionNotificationPeriod(1000);
//кол-во фреймов для срабатывания onMarkerReached.
audioRecord.setNotificationMarkerPosition(10000)
audioRecord.setRecordPositionUpdateListener(new AudioRecord.OnRecordPositionUpdateListener() {
            @Override //разово по достижению определенного кол-ва отданных фреймов
            public void onMarkerReached(AudioRecord recorder) {
            }

            @Override //периодически через каждое указанное кол-во отданных фреймов
            public void onPeriodicNotification(AudioRecord recorder) {
            }
});
```