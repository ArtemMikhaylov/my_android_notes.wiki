### OBSERVER, OBSERVABLE
* [http://www.vogella.com/tutorials/DesignPatternObserver/article.html](http://www.vogella.com/tutorials/DesignPatternObserver/article.html)
* [http://www.javapractices.com/topic/TopicAction.do?Id=156](http://www.javapractices.com/topic/TopicAction.do?Id=156)


### MVC

КАК Я ПОНЯЛ MVC в android:

Есть модель, бизнес логика. Она реализуется не в активити и фрагментах, бизнес логика реализуется либо в методах в самих моделях, либо в каких-то менеджерах, хелперах, не связанных с активити или фрагментами. 

Есть View, это либо xml разметка, либо программно созданные вью, либо и то и другое в комплексе. 

И есть Controller, это Activity и Fragment, то, что связывает View и модель, мы можем установить разные вью (например разные лэйаута для горизонтальной и вертикальной ориентации), можем потенциально работать с разными моделями(под общим интерфейсом для них). 

ВОПРОС ТРЕБУЕТ ДАЛЬНЕЙШЕГО РАЗБОРА с помощью ссылок:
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
Такой прием (действие юзера вызывает изменение модели, а изменение модели вызывает изменение UI) видимо оправдывает себя, когда изменение модели может произойти не от действия юзера (получили пуш о редактировании комментарии другого пользователя, перепесали коммент, и это изменение должно отобразится в UI. Но опять же, в таких случаях обычно используется БД)