**Links**
* http://docs.oracle.com/javase/7/docs/api/java/lang/CharSequence.html
* http://docs.oracle.com/javase/7/docs/api/java/lang/String.html

**Page Navigation**
* [String format](https://github.com/ArtemMikhaylov/my/wiki/Strings-in-JAVA#string-format)
* [Regular expressions](https://github.com/ArtemMikhaylov/my/wiki/Strings-in-JAVA#regular-expressions)


public final class String
extends Object
implements Serializable, Comparable<String>, CharSequence

```java
CharSequence charSequence = "lskdjf";        
String strFromCharSequence = charSequence.toString();
CharSequence charSequenceFromString = string;
```

```java
String[] tokens = lineToParse.split("/");  //разбиваем строку по символу, возвращаем массив строк
```

```java
string.contains("image")  //returns boolean
TextUtils.isEmpty(string);
```
### String format
```xml
<string name="hello">Уважаемый %s, мы рады приветствовать Вас в нашей 
системе.</string>
```
```java
String myName = …… // получаем имя 
String helloStr = getResources().getString(R.string.hello, myName);
```
```xml
<string name="hello" formatted="false">Уважаемый %s, на ваш счет поступило 
%1.2f руб. Спасибо за пользование нашей системой!</string> 
```
```java
String myName = …… // получаем имя 
double debetSum = …. // получаем сумму
String helloStr = getResources().getString(R.string.hello, debetSum, myName); 
```
```java
String.format(
   "Coordinates: lat = %1$.4f, lon = %2$.4f, time = %3$tF %3$tT",
    location.getLatitude(), location.getLongitude(), new Date(location.getTime()));
```
### Regular expressions

[Good post on quisful.net](http://www.quizful.net/post/Java-RegExp)

**Вот примеры основных метасимволов:**

*   **^**     - (крышка, цирркумфлекс) начало проверяемой строки
*   **$**     - (доллар) конец проверяемой строки
*   **.**     - (точка) представляет собой сокращенную форму записи для символьного класса, совпадающего с любым символом
*   **|**     -  означает «или». Подвыражения, объединенные этим способом, называются альтернативами (alternatives)
*   **?**     - (знак вопроса) означает, что предшествующий ему символ является необязательным
*   **+**     -  обозначает «один или несколько экземпляров непосредственно предшествующего элемента
*   *     –  любое количество экземпляров элемента (в том числе и нулевое)
*   **\\d**   –  цифровой символ
*   **\\D**   –  не цифровой символ
*   **\\s**   –  пробельный символ
*   **\\S**   –  не пробельный символ
*   **\\w**   –  буквенный или цифровой символ или знак подчёркивания
*   **\\W**   –  любой символ, кроме буквенного или цифрового символа или знака подчёркивания

```java
//class String
public boolean matches (String regularExpression); 

string.matches("^BACON$");  //
```

### Решение в UNFO 
в выгрузке приходили номера с 7 без +, или вообще без первой цифры.
для россии номер либо 8 либо +7, поэтому надо было преоброзовать номера. 
Стоит заметить, что для набора android может принимать строку телефона с пробелами и скобками (no problem)

```java
public static String getCorrectPhoneNumber(String phone) {
        String correctPhoneNumber = getOnlyNombersOfStringPhone(phone);
        if(correctPhoneNumber.length() == 10) {
            correctPhoneNumber = "+7" + correctPhoneNumber;
        }
        if(correctPhoneNumber.matches("^7\\d{10}$")) {
            correctPhoneNumber = "+" + correctPhoneNumber;
        }
        return correctPhoneNumber;
    }

    private static String getOnlyNombersOfStringPhone(String phone) {
        StringBuilder sb = new StringBuilder();
        for(int i = 0; i < phone.length(); i++) {
            if(Character.isDigit(phone.charAt(i))) {
                sb.append(phone.charAt(i));
            }
        }
        return sb.toString();
    }
```




