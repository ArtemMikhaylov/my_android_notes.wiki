### OBSERVER, OBSERVABLE
* [http://www.vogella.com/tutorials/DesignPatternObserver/article.html](http://www.vogella.com/tutorials/DesignPatternObserver/article.html)
* [http://www.javapractices.com/topic/TopicAction.do?Id=156](http://www.javapractices.com/topic/TopicAction.do?Id=156)


### MVC

* [Java mvc pattern (short example)](http://www.tutorialspoint.com/design_pattern/mvc_pattern.htm)
* http://www.austintek.com/mvc/
* [Oracle Java MVC  (very Big example)](http://www.oracle.com/technetwork/articles/javase/index-142890.html)
* [http://tech.pristine.io/another-take-on-mvc-in-android/](http://tech.pristine.io/another-take-on-mvc-in-android/)
* [http://www.quora.com/Is-there-any-standard-MVC-framework-in-Android-application-development-If-not-is-it-worth-developing-one](http://www.quora.com/Is-there-any-standard-MVC-framework-in-Android-application-development-If-not-is-it-worth-developing-one)
* [http://stackoverflow.com/questions/4916209/which-design-patterns-are-used-on-android/6770903#6770903](http://stackoverflow.com/questions/4916209/which-design-patterns-are-used-on-android/6770903#6770903)
* [http://stackoverflow.com/questions/8693815/java-learning-mvc](http://stackoverflow.com/questions/8693815/java-learning-mvc)
* [Сажаем контроллеры на диету: Android](http://habrahabr.ru/company/redmadrobot/blog/257861/)
* [Вариант реализации MVP + DI(Dagger 2) в Android](http://habrahabr.ru/post/263465/)
* [Хабр: Использование шаблона MVVM (Model-View-ViewModel) в Android](http://habrahabr.ru/company/dataart/blog/272737/)

![http://habrahabr.ru/post/202960/](http://hsto.org/getpro/habr/post_images/0a2/a5c/fbd/0a2a5cfbd5e289e13e451222731608fd.png)

* https://habrahabr.ru/post/276189/
* https://habrahabr.ru/company/rambler-co/blog/277003/
* https://habrahabr.ru/post/276189/


### Пример `"MVC"` для `Android `
http://www.youtube.com/watch?v=aFCgLf4CwM0 

Activity (Observer)
* Act as the `Controller `and as the `View`
* Direct UI actions to be handeled by the model

Model (Observable) 
* Contains the data
* After updating the values of the data, it will notify observers about the changes

```java
public class Model extends Observable {
    int someParametr;

    public void setSomeParametr(int i) {
        someParametr = i;
        setChanged();
        notifyObservers();
    }

}
```
```java
public class MainActivity extends Activity implements Observer {
    Model model = new Model();
    TextView someParamOfModel;
...
    private void init() {
        model.addObserver(this);
    }

    public void onClick(View view) {
        model.setSomeParametr(0);
    }

    @Override
    public void update(Observable observable, Object data) {
        someParamOfModel.setText(model.someParametr);
    }
}
```
Это отличается от практики, когда действие юзера в активити вызывает как изменение модели, так и изменение UI: 
```java
public void onClick(View view) {
        model.setSomeParametr(0);
        someParamOfModel.setText(model.someParametr);
    }
```