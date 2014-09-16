Путь gradle home на Mac:
`/Applications/Android Studio.app/plugins/gradle`

http://developer.alexanderklimov.ru/android/studio/android2-as.php

[Note: If you're developing with Android Studio, select and install the Android Support Repository item instead](https://developer.android.com/tools/support-library/setup.html)

* [Подробно о задачах Gradle](http://habrahabr.ru/post/167227/)
* [Building Your Project with Gradle](http://developer.android.com/sdk/installing/studio-build.html)


Файлы gradlew и graslew.bat являются скриптами, которые запускают обёртки на операционных системах семейств *nix и Windows соответственно.

–`daemon` Каждый раз, когда мы запускаем билд, больше всего расходов идёт на то, чтобы градл проинициализировал себя. Но мы можем попросить градл, чтобы он держал себя в памяти  и каждый вызов из командной строки будет переиспользовать ту версию градла, которая находится в памяти.

* По поводу добавления `jar` библиотеки: 
* Проблема: при запуске проекта: `NoClassDefFoundError`
* Решил: команды в Terminal: 
* `....MyAppProject> gradlew clean` 
* `....MyAppProject> gradlew build`

`build.gradle`

```java
dependencies {
    ...
    compile "com.android.support:support-v4:18.0.+"
}
```
```java
dependencies {
    ...
    compile "com.android.support:appcompat-v7:18.0.+"
}
```
