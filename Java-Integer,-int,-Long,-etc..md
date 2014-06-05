### Integer and int

* [Habrahabr Integer and int](http://habrahabr.ru/post/104231/)
* [Use boxing with care](http://www.javapractices.com/topic/TopicAction.do?Id=197)

```java

        int x = 1;
        Integer y = 2;
//Автоматич развертывание
        if(x == y) { }
//Автоматическое обертывание int в Integer, при передаче int в метод с Integer параметром
        ArrayList<Integer> integers = new ArrayList<Integer>();
        integers.add(x);
        integers.add(y);        
        setNumber(x);
        y.equals(x);
    }
    
    public void setNumber(Integer integer) {
```

Some points to remember:
* be careful with nulls. Auto-unboxing a null object will cause a NullPointerException.
* comparing items with == and equals must be done with care.

If x and y are either both primitives, or both objects, then no boxing occurs: 
 

* Operation_____Two primitives________	      Two objects
* x == _________ compare value________	      compare identity
* x.equals(y)___ does not compile______	compare value

If one item is a primitive, and the other item is a corresponding wrapper object, then boxing can occur:

* Operation	Behavior
* x == y ________	treat as two primitives, and compare value
* x.equals(y)____	does not compile if x is a primitive; otherwise treat as two objects, and compare value

**Realy Be Carefull**

Если будут сравниваться два Integer'a по средством оператора == , то будут сравниваться ссылки на объект, а не значения!!!!  (такое сравнение может корректно сравнивать значения в пределах -127  128, в следствие каэширования какого-то в JAVA)