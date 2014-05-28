* [Android developer Processes and Threads guide](http://developer.android.com/guide/components/processes-and-threads.html)



* [StartAndroid Handler](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/143-urok-80-handler-nemnogo-teorii-nagljadnyj-primer-ispolzovanija.html)

### AsynkTask
* [Android Developer AsynkTask](http://developer.android.com/reference/android/os/AsyncTask.html)
* [StartAndroid AsynkTask](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/149-urok-86-asynctask-znakomstvo-neslozhnyj-primer.html)

```java
new AsyncTask<String, Integer, ArrayList<Event>>() {
            
            @Override
            protected void onPreExecute() {
                super.onPreExecute();
            }

            @Override
            protected ArrayList<Event> doInBackground(String... strings) {
                return null;
            }

            @Override
            protected void onProgressUpdate(Integer... values) {
                super.onProgressUpdate(values);
            }

            @Override
            protected void onPostExecute(ArrayList<Event> events) {
                super.onPostExecute(events);
            }
        }.execute(string);
```

3. Result  - тип, который возвращает `doInBackground`, попадает параметром в `onPostExecute` 