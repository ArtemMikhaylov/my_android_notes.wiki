* [Работа с потоковым аудио (запись)](http://habrahabr.ru/post/137708/)
* [**Медиа. MediaPlayer – аудио/видео плеер, основные возможности**](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/236-urok-126-media-mediaplayer-audiovideo-pleer-osnovnye-vozmozhnosti.html)
* [**Managing Audio Playback** (android developers)](http://developer.android.com/training/managing-audio/index.html)

Создайте папку res/raw и положите в нее какой-нить звуковой файл *.mp3 (видимо такой путь должен быть к аудио файлам в ресурсах...)

Android maintains a separate audio stream for playing music, alarms, notifications, the incoming call ringer, system sounds, in-call volume, and DTMF tones. This is done primarily to allow users to control the volume of each stream independently.