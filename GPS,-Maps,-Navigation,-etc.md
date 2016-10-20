* [**Google Developer Console**](https://console.developers.google.com/project)

**Page Navigation**
* [GPS, Network providers, LocationManager, LocationListener](https://github.com/ArtemMikhaylov/my/wiki/GPS,-Maps,-Navigation,-etc#gps-network-providers-locationmanager-locationlistener)
* [Google Maps](https://github.com/ArtemMikhaylov/my/wiki/GPS,-Maps,-Navigation,-etc#google-maps)
* [Define adress, city, country, etc](https://github.com/ArtemMikhaylov/my/wiki/GPS,-Maps,-Navigation,-etc#define-address-city-country)


**Links**
* [GPS контроль для персонального использования (часть 2. Обзор систем)](http://habrahabr.ru/company/euler2012/blog/244731/)
* [Маршруты на картах Google в Android-приложении](http://habrahabr.ru/post/244229/)
* [Библиотека, используется в Тюмень.Транспорт](https://github.com/nutiteq)
* [библиотека для поиска маршрута](https://github.com/bliksemlabs/rrrr)
* [Навигация в помещениях с iBeacon и ИНС](http://habrahabr.ru/post/245325/)
* [GPS-монитор под андроид «KidsTrack»](http://habrahabr.ru/post/257443/)
* [Исследование Google Play Services: Place Picker & Autocomplete](http://habrahabr.ru/post/270217/) (Google Places API for android, информация о месте выбранном на карте, поиск места через autocomplete список, все из коробки)
* [Хабр Маршруты на картах Google в Android-приложении](http://habrahabr.ru/post/275019/)

### GPS, Network providers, LocationManager, LocationListener
* [**Определение местоположения. GPS координаты.**](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/291-urok-138-opredelenie-mestopolozhenija-gps-koordinaty.html)

```xml
<!-- дает доступ только к Network-провайдеру. -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<!-- позволит нам использовать и Network и GPS -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

```java
LocationManager locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
//returns true if the provider exists and is enabled
locationManager.isProviderEnabled(LocationManager.GPS_PROVIDER);
```
```java
public void requestLocationUpdates (String provider, long minTime, float minDistance, LocationListener listener)
//minTime - minimum time interval between location updates, in milliseconds.
//Если хотите получать координаты без задержек – передавайте 0. Но учитывайте, 
//что это только минимальное время. Реальное ожидание может быть дольше. 
//minDiatance - minimum distance between location updates, in meters
// Т.е. если ваше местоположение изменилось на указанное кол-во метров, то вам придут новые координаты.
//These two parameters work in AND relation, so in order to receive location update, both of their conditions need to be //achieved (i.e. more then 5 seconds has passed, and the distance change is greater than 10 meters).
locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 1000 * 10, 10, locationListener);
locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER, 1000 * 10, 10, locationListener);
```
```java
 @Override
  protected void onPause() {
    super.onPause();
    locationManager.removeUpdates(locationListener); //отключаем слушателя 
  }
```

```java
private void showLocation(Location location) {
    if (location == null)
        return;
    if (location.getProvider().equals(LocationManager.GPS_PROVIDER)) {
        ...
```
Преобразуем Location в String
```java
String.format(
    "Coordinates: lat = %1$.4f, lon = %2$.4f, time = %3$tF %3$tT",
     location.getLatitude(), location.getLongitude(), new Date(location.getTime()));
```
открываем настройки, чтобы пользователь мог включить или выключить провайдер
```java
startActivity(new Intent(android.provider.Settings.ACTION_LOCATION_SOURCE_SETTINGS));
```
Есть еще третий тип провайдера - PASSIVE_PROVIDER. Сам по себе этот провайдер никакие данные не вернет. Но повесив на него слушателя, вы сможете получать данные о местоположении, когда кто-то еще в системе пытается определить местоположение через обычные провайдеры. Система будет дублировать результаты и вам.

Еще методы LocationManager'a
```java
public List<String> getAllProviders () //вернет вам список всех доступных провайдеров.
public List<String> getProviders (boolean enabledOnly) //вернет либо все, либо только включенные
```
Объект Location кроме координат, времени и провайдера имеет еще несколько атрибутов, которые могут прийти и пустыми:
```java
public float getAccuracy () //точность показания в метрах
public double getAltitude () //высота над уровнем моря в метрах
public float getSpeed () //скорость движения в м/с
public float getBearing () //насколько я понял, это угол, на который текущая траектория движения отклоняется от траектории на север.
```

### Define Address (City, country)

```java
public void defineLocation() {
        LocationManager locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
        Location location = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);
        if(location != null) {
            Geocoder gcd = new Geocoder(getBaseContext(), Locale.getDefault());
            List<Address> addresses = null;
            try {
                addresses = gcd.getFromLocation(location.getLatitude(), location.getLongitude(), 1);
            } catch (IOException e) {
                e.printStackTrace();
            }
            if (addresses.size() > 0)
                Log.d("CITY: " ,  addresses.get(0).getLocality());
        }
    }
```




### Google Maps
* [**Google Developer Console**](https://console.developers.google.com/project)
* [Google maps. Создание и настройка проекта. Карта, камера, события](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/306-urok-139-google-maps-sozdanie-i-nastrojka-proekta-karta-kamera-sobytija.html)
* [ Google maps. Свои объекты на карте](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/307-urok-140-google-maps-svoi-obekty-na-karte.html)
* [Android map v2 zoom to show all the markers](http://stackoverflow.com/questions/14828217/android-map-v2-zoom-to-show-all-the-markers)

Создаем приложение в консоли, включаем api google maps v2, Берем sha1, и создаем клиента в консоли.