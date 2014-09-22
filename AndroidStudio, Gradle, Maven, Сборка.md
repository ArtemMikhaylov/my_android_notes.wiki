Для того, чтобы добавить проектную библиотеку собранную на gradle обычным способом к не gradle проекту.
То нужно делать все как обычно, но импортировать не всю папку библиотеки, а только папку `main`


* [GitHub Android-Gradle-Examples](https://github.com/Goddchen/Android-Gradle-Examples)

* [http://developer.alexanderklimov.ru/android/theory/gradle.php](Klimov gradle)



Путь gradle home на Mac:
`/Applications/Android Studio.app/plugins/gradle`

* http://developer.alexanderklimov.ru/android/studio/android2-as.php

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

build.gradle (socialnetworks apidemo)
```
apply plugin: 'android'

android {
    compileSdkVersion 19
    buildToolsVersion "19.1.0"

    defaultConfig {
        minSdkVersion 9
        targetSdkVersion 19
        versionCode 3
        versionName "0.3.3"
    }

    signingConfigs {
        release {
            storeFile file(System.getenv("ASN_KEYSTORE"))
            storePassword System.getenv("ASN_KEYSTORE_PASSWORD")
            keyAlias System.getenv("ASN_KEY_ALIAS")
            keyPassword System.getenv("ASN_KEY_PASSWORD")
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            runProguard false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.txt'
        }
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:19.+'
    compile project(':library')

    // for displaying avatars
    compile 'com.squareup.picasso:picasso:2.2.0@jar'
    // to display facebook avatar: https://github.com/square/picasso/issues/166
    compile 'com.squareup.okhttp:okhttp:1.5.4@jar'
}
```

### Problems

1. [where find jdk 7  on Mac (Android L required jdk 7)](http://stackoverflow.com/questions/6267392/how-do-i-use-jdk-7-on-mac-osx)
Look in /Library/Java/JavaVirtualMachines (not /System) (Not System Library!!!)

