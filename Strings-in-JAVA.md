```java
String[] tokens = lineToParse.split("/");  //разбиваем строку по символу, возвращаем массив строк
```

### Regular expressions

[Good post on quisful.net](http://www.quizful.net/post/Java-RegExp)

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
        if(correctPhoneNumber.matches("^7\\d\\d\\d\\d\\d\\d\\d\\d\\d\\d$")) {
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