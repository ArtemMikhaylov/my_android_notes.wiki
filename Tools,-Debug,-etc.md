* [Debugging with Android Studio](https://developer.android.com/sdk/installing/studio-debug.html)
* [Борьба с утечками памяти в Android](http://habrahabr.ru/company/badoo/blog/240479/)
* Dump памяти,  MAT, 

```xml
xmlns:tools="http://schemas.android.com/tools"
...
tools:text="10 июня - 12 июля"
```

### Source Tree

Рекомендации по созданию и использованию ключа с первого раза дл SourceTree, BitBucket, SHH Agent

1) Генерируем !приватный! ключ с !passprase! Обязательно указываем кастомную директорию. Save as Private. Затем не закрывае диалог, load этот ключ. Копируем его, добавляем на Bitbucket. Затем, при клонировании проекта, отвечая на диалоги, опять загружаем данный ключ. И все должно работать )))