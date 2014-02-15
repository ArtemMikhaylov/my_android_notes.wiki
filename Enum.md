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

Другой вопрос когда правильнее использовать Enum ?
Когда делал игру морской бой, делал так:
```java
abstract public class Ship {
    int size;
    String name;
    int countWounded = 0;
    boolean isKilled = false;

    public int getSize(){
        return size;
    }

    public String getName(){
        return name;
    }

    public void setWounded(){
        countWounded++;
        if (countWounded == size)
            isKilled = true;
    }

    public boolean getIsKilled(){
        return isKilled;
    }
}

public class Boat extends Ship {

    public Boat(){
        size = 1;
        name = "Boat";
    }
}
```
Пожалуй в данном случае правильнрее было бы использовать Enum:
```java
public enum ShipEnum {
    BOAT(1),
    DESTROYER(2),
    SUBMARINE(3),
    BATTLESHIP(4);

    int size;
    int countWounded = 0;
    boolean isKilled = false;

    ShipEnum(int size) {
        this.size = size;
    }

    public int getSize(){
        return size;
    }

    public void setWounded(){
        countWounded++;
        if (countWounded == size)
            isKilled = true;
    }

    public boolean getIsKilled(){
        return isKilled;
    }
}
``` 
Стоп, или наоборот невозможно в данном случае использовать Enum. Позволяет ли Enum создать несколько экземпляров своего члена, несколько BOAT например. Скорее всего, что нет.


* [http://www.quizful.net/post/java_enums](http://www.quizful.net/post/java_enums)
* [Java tutorial](http://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
* [перевод Java  туториала](http://easy-code.ru/lesson/enum-types-java - перевод java туториала)