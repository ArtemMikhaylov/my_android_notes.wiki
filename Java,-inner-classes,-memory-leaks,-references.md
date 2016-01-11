* [Основные причины утечек, MAT, WeakReference ?Observer?](http://habrahabr.ru/company/sebbia/blog/243537/)
* [LeakCanary — помощник в поиске утечек памяти](http://habrahabr.ru/post/257633/)
* [Борьба с утечками памяти в Android](http://habrahabr.ru/company/badoo/blog/240479/)
* [Используем Hierarchy Viewer для оптимизации Android приложения](http://habrahabr.ru/post/173109/)
* [Утечки, MAT](http://habrahabr.ru/company/sebbia/blog/243537/) 

### Внутренние классы

Внутренний нестатический класс (будь он анонимный или нет), содержит неявную ссылку на внешний объект. Именно поэтому из кода мы напрямую обращаемся к полям и методам внешнего класса:
```java
handler = new Handler() {
      public void handleMessage(android.os.Message msg) {
        tvInfo.setText("Закачано файлов: " + msg.what); //обращаемся напрямую к полю активити, которое содержит данный анонимный Handler
   };
}
```
Внутренниий статический класс такой ссылки не имеет, и если мы хотим из него обращаться к внешнему объекту, то нам нужно самостоятельно передать в объект внутреннего статического класса, ссылку на внешний объект (или его поля).
```java
public static class WeakyHander extends Handler {
        private TextView textView;

        public WeakyHander(TextView textView) {
            this.textView = textView;
        }

        @Override
        public void handleMessage(Message msg) {
            textView.setText("msg" + msg.what);    
        }
    }
```
Внутренний статический класс полезно использовать вместо нестатического внутреннего, когда существует опасность утечки памяти, из-за ссылки на внешний объект. В таком случае внутренний статический класс должен использовать `WeakReference` (об этом далее) (разумеется так же можно использовать отдельный (не внутренний) класс с weakReference)

### Утечки памяти

Garbage collector удаляет объект когда его больше не ведут никакие сильные ссылки.

References:
* Strong references  (обычные)
* `java.lang.ref.WeakReference<T>`  - не учитывает garbageCollector. Т.е. как только на объект ссылаются только слабые ссылки, объект будет освобожден.
* `java.lang.ref.SoftReference<T>` - чуть посильнее чем week, объект будет отчищен, только когда JVM столкнется с проблемами с памятью. !Не стоит полагаться на SoftReference, так как зависит от конкретной реализации JVM. В android особенно.

Потенциальные утечки:
* **Статические ссылки**  (garbage collector не отчищает статические ссылки, они живут до тех пор, пока живет приложение).  В частности это касается синглтонов  - используйте только там, где действительно нужно. 
* **Подписчики (Listener'ы)** - ПРАВИЛО! - если подписался на какое-либо событие, то от него обязательно нужно отписаться.
* **Нестатические внутренние классы** - каждый содержит ссылку на внешний. Опасно при юзании хэндлера. 

### Опыт Yandex по применению WeakReference в Listener'e

Подписка на события LocationManager ("LocationManager после удаления listener'a зачем то держал ссылку на него еще минут 10", в то время ка listener у них держит ссылку на толстое activity.
```java
LocationManager locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
LocationProvider provider = locationManager.getProvider(LocationManager.NETWORK_PROVIDER);
        if(provider != null) {
            locationManager.requestLocationUpdates(
                    provider.getName(),
                    MIN_TIME,
                    MIN_DIATANCE,
                    locationListener
            );
        }       
...
//удаляем listener, но хз почему ссылка в manager'e хранилась еще минут 10
locationManager.removeUpdates(locationListener); 
```
Решение: (соответственно, если на activity ссылается только listener, то оно будет уничтожено, висеть в памяти 
останется только сам listener)
```java
    private static class NotLeakyLocationListener implements LocationListener {
        private WeakReference<MainActivity> activity;

        public NotLeakyLocationListener(MainActivity activity) {
            this.activity = new WeakReference<MainActivity>(activity);
        }
        //..
    }
```
### Пример фиксинга утечки с хэндлером

* [Борьба с утечкой памяти android habr](http://habrahabr.ru/company/badoo/blog/240479/)

```java
private Handler mHandler = new Handler();
    
    private void someMethod() {
        mHandler.postDelayed(new Runnable() {
            @Override
            public void run() {
                tvName.setText("someText");
            }
        }, 5000);
    }
```

Сообщения предназначенные для Handler содержат ссылку на сам Handler (а следовательно и на Activity). 

Итак, после того как мы поместили `Runnable `или `Message `в `Handler`, он будет хранится в списке сообщений в `LooperThread `до тех пор, пока сообщение не отработает. Вполне очевидно, что если мы поместим отложенное сообщение, то оно будет лежать в памяти до тех пор, пока не настанет его время. Вместе с сообщением в памяти будут лежать все объекты, на которые ссылается сообщение, явно и неявно.

Для избежания утечек нужно обязательно:
```java
    @Override
    public void onDestroy() {
        super.onDestroy();
        mHandler.removeCallbacksAndMessages(null);
    }
```
Пример решения использования static class and weak reference instead removeCallbacksAndMessages:
Нужно по ситуации сделать или handler или runnable статическим классом с weakReference

Handler, который запускает сам себя через каждую секунду
```java
 public static class LeakyHander extends Handler {
        private WeakReference<Activity> weakActivity;

        public LeakyHander(Activity activity) {
            weakActivity = new WeakReference<Activity>(activity);
        }

        @Override
        public void handleMessage(Message msg) {
            Activity activity = weakActivity.get();
            if(activity == null)
                return;
            textView.setText("msg" + msg.what);
            this.sendEmptyMessageDelayed(0, 1000);
        }
    }
```
* [http://habrahabr.ru/company/sebbia/blog/243537/](http://habrahabr.ru/company/sebbia/blog/243537/)
Применение WeakReference особенно полезно для наследников класса View — ведь у них нет метода onPause и не совсем понятно, в какой момент они должны отписываться от уведомления. 
