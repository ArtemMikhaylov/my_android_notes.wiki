```java
enum Season { WINTER, SPRING, SUMMER, AUTUMN }
```
Элементы enum Season (WINTER, SPRING и т.д.) - это статически доступные экземпляры enum-класса Season. Их статическая доступность позволяет нам выполнять сравнение с помощью оператора сравнения ссылок ==. Пример:
```java
Season season = Season.SUMMER; 
if (season == Season.AUTUMN) season = Season.WINTER;
```
Пример (ordinal() - выводит порядковый номер элемента):
```java
Season season = Season.WINTER; 
System.out.println("season.name()=" + season.name() + " season.toString()=" + season.toString() + " season.ordinal()=" + season.ordinal()); 
```
Будет выведено:
```java
season.name()=WINTER season.toString()=WINTER season.ordinal()=0
```
```
Season season = Season.valueOf(name);  //возвращает элемент перечисления по имени
```
Получение всех элементов перечисления
```java
System.out.println(Arrays.toString(Season.values()));
[WINTER, SPRING, SUMMER, AUTUMN]  //получим вывод
```
![poto](http://radikal.ua/data/upload/c2184/ba193/eaa8f2b24f.png)

![photo](http://radikal.ua/data/upload/69fda/fb1a9/65beb89813.png)

содержит в себе экземпляры своих же наследников JERRY, BOBBY, PHIL, которые
могут передавать что-то в общий конструктор, а потому иметь индивидуальные даные, 
а так же могут иметь переопред. методы. ATTENTION! конструктор приватный, может быть только один экземпляр каждого элемента!

```java
public enum Day {
    SUNDAY, MONDAY, TUESDAY, WEDNESDAY,
    THURSDAY, FRIDAY, SATURDAY
}
```

```java
public class EnumTest {
    Day day;
 
    public EnumTest(Day day) {
        this.day = day;
    }
 
    public void tellItLikeItIs() {
        switch (day) {
            case MONDAY:
                System.out.println("Mondays are bad.");
                break;
 
            case FRIDAY:
                System.out.println("Fridays are better.");
                break;
 
            case SATURDAY: case SUNDAY:
                System.out.println("Weekends are best.");
                break;
 
            default:
                System.out.println("Midweek days are so-so.");
                break;
        }
    }
```



* [http://www.quizful.net/post/java_enums](http://www.quizful.net/post/java_enums)
* [Java tutorial](http://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
* [перевод Java  туториала](http://easy-code.ru/lesson/enum-types-java - перевод java туториала)

* http://habrahabr.ru/post/101280/ - что то продвинутое