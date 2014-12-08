* [Debugging with Android Studio](https://developer.android.com/sdk/installing/studio-debug.html)
* [Борьба с утечками памяти в Android](http://habrahabr.ru/company/badoo/blog/240479/)
* [Используем Hierarchy Viewer для оптимизации Android приложения](http://habrahabr.ru/post/173109/)
* [Утечки, MAT](http://habrahabr.ru/company/sebbia/blog/243537/) 

**Page navigation**
* [DDMS](https://github.com/ArtemMikhaylov/my/wiki/Tools,-Debug,-SourceTree,-Git,-DDMS#ddms)
* [Source Tree](https://github.com/ArtemMikhaylov/my/wiki/Tools,-Debug,-SourceTree,-Git,-DDMS#source-tree)
* [Git](https://github.com/ArtemMikhaylov/my/wiki/Tools,-Debug,-SourceTree,-Git,-DDMS#git)
* [APK Decompiling, etc](https://github.com/ArtemMikhaylov/my/wiki/Tools,-Debug,-SourceTree,-Git,-DDMS#apk-decompiling)

```xml
xmlns:tools="http://schemas.android.com/tools"
...
tools:text="10 июня - 12 июля"
```

### DDMS
* [Выжимаем максимум из DDMS](http://habrahabr.ru/post/222199/)
* [Можно что-то черпнуть про dump кучи c помощью ddms и mat](http://habrahabr.ru/post/116163/)

**Note Отличия LogCat Studio/DDMS** 
* В DDMS более читабельно, за счет разделения по столбикам
* Но в студии можно увидеть более подробную информацию об ошибки, + ссылки идут прямо в код

**Status Native** для потока, означает что выполняется обработка пользовательского кода (т.е. который мы написали)

**Если GC (Garbage Collector) Thread** использует слишком много процессорного времени, то это повод забеспокоится, возможно где-то создается много мусора

**Note практика профайлинга** Нас интересуют прежде всего 2 столбика:
*  1)время Incl (здесь смотрим наши методы, и заходя в них, уже смотрим что конкретно там ест память) 
*  2) Сall/Recurse (кол-во вызовов метода) (можно посмотреть наприм как часто вызывался Garbage Collector, если вызывался слишком часто, то мб нужно меньше создавать объектов, и больше переиспользовать)


### Source Tree

Рекомендации по созданию и использованию ключа с первого раза дл SourceTree, BitBucket, SHH Agent

1) Генерируем !приватный! ключ с !passprase! Обязательно указываем кастомную директорию. Save as Private. Затем не закрывае диалог, load этот ключ. Копируем его, добавляем на Bitbucket. Затем, при клонировании проекта, отвечая на диалоги, опять загружаем данный ключ. И все должно работать )))

### Git

* [http://www.androidteach.com/2013/02/git-bitbucket.html](http://www.androidteach.com/2013/02/git-bitbucket.html)
* [http://githowto.com/ru](http://githowto.com/ru)
* [http://crazycode.net/blog/5-versioning/8-git-main-commands](http://crazycode.net/blog/5-versioning/8-git-main-commands)

ERROR: LF will be replaced by CRLF
* http://stackoverflow.com/questions/5834014/lf-will-be-replaced-by-crlf-in-git-what-is-that-and-is-it-important

After change gitignore
* http://stackoverflow.com/questions/5834014/lf-will-be-replaced-by-crlf-in-git-what-is-that-and-is-it-important

* [GitHub throug Tor](http://habrahabr.ru/post/244869/)

### APK decompiling
* утилита xml-apk-parser
* [Модификация исходного кода android-приложения с использованием apk-файла](http://habrahabr.ru/post/244457/)