### OBSERVER, OBSERVABLE
* [http://www.vogella.com/tutorials/DesignPatternObserver/article.html](http://www.vogella.com/tutorials/DesignPatternObserver/article.html)
* [http://www.javapractices.com/topic/TopicAction.do?Id=156](http://www.javapractices.com/topic/TopicAction.do?Id=156)


### MVC

ВОПРОС ТРЕБУЕТ ДАЛЬНЕЙШЕГО РАЗБОРА с помощью ссылок:
* [Java mvc pattern (short example)](http://www.tutorialspoint.com/design_pattern/mvc_pattern.htm)
* http://www.austintek.com/mvc/
* [Oracle Java MVC  (very Big example)](http://www.oracle.com/technetwork/articles/javase/index-142890.html)
* [http://tech.pristine.io/another-take-on-mvc-in-android/](http://tech.pristine.io/another-take-on-mvc-in-android/)
* [http://www.quora.com/Is-there-any-standard-MVC-framework-in-Android-application-development-If-not-is-it-worth-developing-one](http://www.quora.com/Is-there-any-standard-MVC-framework-in-Android-application-development-If-not-is-it-worth-developing-one)
* [http://stackoverflow.com/questions/4916209/which-design-patterns-are-used-on-android/6770903#6770903](http://stackoverflow.com/questions/4916209/which-design-patterns-are-used-on-android/6770903#6770903)
* [http://stackoverflow.com/questions/8693815/java-learning-mvc](http://stackoverflow.com/questions/8693815/java-learning-mvc)

![http://habrahabr.ru/post/202960/](http://hsto.org/getpro/habr/post_images/0a2/a5c/fbd/0a2a5cfbd5e289e13e451222731608fd.png)

Судя по всему MVC в Android'e не используется, потому что, вроде как у контроллера должна быть возможность регистрации нескольких View, отсюда activity не может считаться отдельным от view контроллером. Оно не разрывно связано с одним View. Но не вижу в этом абсолютно ни какой проблемы. Так как активити всегда одно на экране. Я вообще решительно не вижу никакой необходимости создавать прослойку между View и Model в виде Сontroller'a. Модели и так не зависят от UI. Layout'ы, будь они в разметке, или являются View объектами, так же могут быть использованы где угодно сколько угодно раз.  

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
Это отличается от стандартной практики, когда действие юзера в активити вызывает как изменение модели, так и изменение UI: 
```java
public void onClick(View view) {
        model.setSomeParametr(0);
        someParamOfModel.setText(model.someParametr);
    }
```
Такой прием(действие юзера вызывает изменение модели, а изменение модели вызывает изменение UI) пожалуй может быть полезен, если например, модель может поменяться в результате воздействия, не знаю, мб какого-нибудь сервиса на нее. Чего-то не связанного с активити, и у чего так же есть ссылка на данную модель. Или если запускается длительный асинхронный процесс в модели, по ее изменению (эпик фильтрация какая-нибудь). Но, как мне кажется, в большинстве случаев данных подход избыточен. 