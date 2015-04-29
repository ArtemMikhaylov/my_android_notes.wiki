**See Also**
* [Multimedia, MediaPlayer](https://github.com/ArtemMikhaylov/my/wiki/Multimedia#mediaplayer)

http://stackoverflow.com/questions/17072421/embed-youtube-video-inside-an-android-app


**Links**
* [Streaming Video in Android Apps](http://code.tutsplus.com/tutorials/streaming-video-in-android-apps--cms-19888)


```xml
<VideoView
     android:id="@+id/myVideo"
     android:layout_width="match_parent"
     android:layout_height="match_parent"
     android:layout_gravity="center"/>
```
При отображении не меняет ratio, При нехватке места ужимается пропорционально.

```java
VideoView vidView = (VideoView)findViewById(R.id.myVideo);
        
Uri vidUri = Uri.parse(vidAddress);
vidView.setVideoURI(vidUri);
vidView.start();
```
rtsp .mov Показ стартует с задержкой в 20сек. Показывается ровно, без заеданий. Видео и звук (galaxy s4 api 21)
```java
String vidAddress = "rtsp://a2047.v1412b.c1412.g.vq.akamaistream.net/5/2047/1412/1_h264_350/1a1a1ae555c531960166df4dbc3095c327960d7be756b71b49aa1576e344addb3ead1a497aaedf11/8848125_1_350.mov";
```


### YouTube

```java
http://gdata.youtube.com/feeds/mobile/videos/VIDEO_ID
```
метод открытого YouTube api, который возвращает много данных о видео, в т.ч. картинки-placeholder'ы, rtsp ссылку, описание и.т.д.и в VideoView поидее надо проигрывать rtsp, но у меня там только звук идет почему-то (исли вместо видио картинка, то картинка показывается, а видео нет, хз, вообщем времени нет экспериментировать, решил использовать youtube library)


### Alternative libraries for streaming

rtsp крайне хреново стримится, c домофона rtsp поток удалось простримить только через vitimeo (но там была большая задержка перед проигрыванием видео, и vitimeo вроде платный) и через rtsp viewr https://play.google.com/store/apps/details?id=com.gst_sdk_tutorials.rtspviewersf&hl=ru  на github'e есть исходники. Основан на GStreamer, https://github.com/jaroslavas/Gstreamer-Android-example, на нем тоже стримится, и лехче собрать на android studio.  
