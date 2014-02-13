```java
enum Season { WINTER, SPRING, SUMMER, AUTUMN }
```
```java
public enum Planet {
    MERCURY (3.303e+23, 2.4397e6),
    VENUS   (4.869e+24, 6.0518e6),
    EARTH   (5.976e+24, 6.37814e6),
    MARS    (6.421e+23, 3.3972e6),
    JUPITER (1.9e+27,   7.1492e7),
    SATURN  (5.688e+26, 6.0268e7),
    URANUS  (8.686e+25, 2.5559e7),
    NEPTUNE (1.024e+26, 2.4746e7);
 
    private final double mass;   // в килограммах
    private final double radius; // в метрах
    Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
    }
    private double mass() { return mass; }
    private double radius() { return radius; }
 
    // гравитационная постоянная
    public static final double G = 6.67300E-11;
 
    double surfaceGravity() {
        return G * mass / (radius * radius);
    }
    double surfaceWeight(double otherMass) {
        return otherMass * surfaceGravity();
    }
```


содержит в себе экземпляры своих же наследников JERRY, BOBBY, PHIL, которые
могут передавать что-то в общий конструктор, а потому иметь индивидуальные даные, 
а так же могут иметь переопред. методы.

* [http://www.quizful.net/post/java_enums](http://www.quizful.net/post/java_enums)
* [Java tutorial](http://docs.oracle.com/javase/tutorial/java/javaOO/enum.html)
* [перевод Java  туториала](http://easy-code.ru/lesson/enum-types-java - перевод java туториала)