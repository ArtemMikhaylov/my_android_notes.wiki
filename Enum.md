```java
enum Season { WINTER, SPRING, SUMMER, AUTUMN }
```
![poto](http://radikal.ua/data/upload/c2184/ba193/eaa8f2b24f.png)

![photo](http://radikal.ua/data/upload/69fda/fb1a9/65beb89813.png)

содержит в себе экземпляры своих же наследников JERRY, BOBBY, PHIL, которые
могут передавать что-то в общий конструктор, а потому иметь индивидуальные даные, 
а так же могут иметь переопред. методы.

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

```java

```
* [http://www.quizful.net/post/java_enums](http://www.quizful.net/post/java_enums)
* [Java tutorial](http://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
* [перевод Java  туториала](http://easy-code.ru/lesson/enum-types-java - перевод java туториала)