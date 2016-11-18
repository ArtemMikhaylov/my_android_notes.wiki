**See Also**
* [Keytool, Authorisation](https://github.com/ArtemMikhaylov/my/wiki/Keytool,-Authorisation)

**Page navigation**
* [Android Studio](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#android-studio)
* [Git](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#git)
* [Source Tree](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#source-tree)
* [Gradle](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#gradle)
* [Library publishing](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#library-publishing)
* [Templates](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-git#templates)

### Android Studio 
* [Методы лечения различных ошибок в Android Studio при разработке проекта](http://habrahabr.ru/post/270479/)

* [Eliminate Lags & Stutters in Android Studio](http://geek.moneylover.me/android-studio-eliminate-shutter-n-lag/)
Note: instead of changing default values in default config file. It's better to create your own with the same name, and put it to %USER_PROFILE%/.AndroidStudio1.4  folder, and overwrite only values you want. (just copy studio64.exe.vmoptions and remove all strings you don't want overwrite)

**!!! среда не будет видеть ресурсы? пока gradle не пройдет успешно синхронизацию (синхронизация может провалится и если каких то ресурсов не хватает)**

* http://stackoverflow.com/questions/17893372/error-building-project-in-android-studio-error-no-resource-found-that-matches

### Если не видно устройство

то нужно во-первых, чтоб были настройки разработчика на нем. А во-вторых нужен драйвер под каждое устройство. Можно попросить windows сделать поиск драйвера в интернете [см здесь](http://developer.android.com/tools/extras/oem-usb.html).  

При этом на телефоне возможно будет необходимо выбрать тип соединения, позволяющий взаимодействие, установку программ, при подключении USB (а не зарядка, например). При этом телефон может попасть в Диспетчер устройств-> переносные устройства
 

### Git

* [http://www.androidteach.com/2013/02/git-bitbucket.html](http://www.androidteach.com/2013/02/git-bitbucket.html)
* [http://githowto.com/ru](http://githowto.com/ru)
* [http://crazycode.net/blog/5-versioning/8-git-main-commands](http://crazycode.net/blog/5-versioning/8-git-main-commands)

ERROR: LF will be replaced by CRLF
* http://stackoverflow.com/questions/5834014/lf-will-be-replaced-by-crlf-in-git-what-is-that-and-is-it-important

After change gitignore
* http://stackoverflow.com/questions/5834014/lf-will-be-replaced-by-crlf-in-git-what-is-that-and-is-it-important

* [GitHub throug Tor](http://habrahabr.ru/post/244869/)

### Gitignore
* [git ignore](http://stackoverflow.com/questions/16736856/what-should-be-in-my-gitignore-for-an-android-studio-project)

GITIGNORE сразу запиливать нужно, при первом же коммите

[создание .gitignore на windows](http://fkn.ktu10.com/?q=node/4049)

### Source Tree

Рекомендации по созданию и использованию ключа с первого раза дл SourceTree, BitBucket, SHH Agent

1) Генерируем !приватный! ключ с !passprase! Обязательно указываем кастомную директорию. Save as Private. Затем не закрывае диалог, load этот ключ. Копируем его, добавляем на Bitbucket. Затем, при клонировании проекта, отвечая на диалоги, опять загружаем данный ключ. И все должно работать )))

* [GitLab with SourceTree](https://forum.gitlab.com/t/configure-sourcetree/600/5)

### Gradle
* [Build System Overview ANDROID DEVELOPERS](http://developer.android.com/sdk/installing/studio-build.html)
* [GitHub Android-Gradle-Examples](https://github.com/Goddchen/Android-Gradle-Examples)
* [Klimov gradle](http://developer.alexanderklimov.ru/android/theory/gradle.php)
* [Подробно о задачах Gradle](http://habrahabr.ru/post/167227/)
* [Android разработка — Gradle JarJar plugin](http://habrahabr.ru/company/tcsbank/blog/260707/)
* [Разносим общий функционал приложений и конфигурации Gradle в отдельные модули](http://habrahabr.ru/post/267311/)
* [Gradle: 5 полезностей для разработчика](http://habrahabr.ru/company/redmadrobot/blog/271269/)
* [Хабр, блог Mail ru,  можно глянуть пример с flavors buildTypes и sourceSets для них](http://habrahabr.ru/company/mailru/blog/273781/)

First of all:

* Using the Gradle wrapper (instead of the local Gradle installation) ensures that you always run the version of Gradle defined in the properties file. To configure your project to use a newer version of Gradle, edit the properties file and specify the new version there.

**Файл gradle-wrapper.properties** (папка gradle -> папка wrapper)
```groovy
#Wed Oct 21 11:34:03 PDT 2015
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-2.8-all.zip
```

`distributionUrl=https\://services.gradle.org/distributions/gradle-2.8-all.zip`  - version of gradle, also can see [in android studio](http://stackoverflow.com/a/30742991/3165400)

```groovy
// Top-level build file where you can add configuration options common to all sub-projects/modules.

buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:1.5.0'  //version of android pluging

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        jcenter()
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```

Android Studio сама выставляет актуальные версии gradle и плагина при создании проекта. Проверить актуальную версию плагина можно [здесь](http://developer.android.com/intl/ru/tools/revisions/gradle-plugin.html) 
или на [jcenter](https://bintray.com/android/android-tools/com.android.tools.build.gradle/view)

релизы версий gradle можно посмотреть https://docs.gradle.org/current/release-notes или http://gradle.org/gradle-download/ или https://services.gradle.org/distributions


* `build.gradle` в папке модуля (здесь можно добавить всего одну волшебную строчку и нужная библиотека сама скачается из интернета и установится в проекте.) Сама библиотека скачивается с специального хранилища-репозитория. По умолчанию jcenter (раньше по умолчанию был maven central)

Exemple from Android Developers (and much more examples and explanations in [Configuring Gradle Builds](http://developer.android.com/intl/ru/tools/building/configuring-gradle.html))
```groovy
apply plugin: 'com.android.application'

android {
    compileSdkVersion 19
    buildToolsVersion "19.0.0"

    defaultConfig {
        minSdkVersion 8
        targetSdkVersion 19
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    compile project(":someProjectLibrary")
    compile 'com.android.support:appcompat-v7:19.0.1'
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
```
If there's some project library in dependencies, you should also include it to `settings.gradle` 
```groovy
include ':app', ':someProjectLibrary'
```

`minifyEnabled true` - использовать proguard

Вы, например, можете создавать альтернативные папки с ресурсами и с помощью build.gradle подключить их к проекту. (Только помните, что вам нужно избегать конфликта имён при слиянии всех файлов при сборке.)

```groovy
android {
    ...
    sourceSets {
        main {
            res {
                srcDirs = [
                    'src/main/res', 
                    'src/main/presentations/animations', 
                    'src/main/presentations/layouts']
            }
        }
    }
}
```

### Exemples and possibilities of Dependencies block
Too see all dependencies with inner dependencies of project, use at root folder of project:
```groovy
gradlew.bat app:dependencies
```

```groovy
dependencies {
    compile('com.google.android.gms:play-services:4.3.23@aar') { exclude module: 'support-v4' }
}
```

**Все время работать с релизным ключом**
```groovy
    //после defaultConfig 
    signingConfigs {
        release {
            storeFile file('C:/Direction/ToKeyStotr/keystore.jks')
            storePassword "yourStorePassword"
            keyAlias "yourKeyAlias"
            keyPassword "yourKeyPassword"
        }
    }

    buildTypes {
        release {
            debuggable true
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
        debug {
            signingConfig signingConfigs.release
        }
    }
```

### Product flavors

[Android developres: Work with build variants](http://developer.android.com/intl/ru/tools/building/configuring-gradle.html#workBuildVariants)

Если нужно несколько версий приложения (например full и demo). Можно собирать две apk благодаря настройкам в gradle, для них будут разные pachage (поле aplicationId в gradle). И например, если одно из активити будет различаться в этих версиях, то нужно написать дублирующее активити для второго flavor в соответствующей дирректории. 

[2. Расширяем BuildConfig (Хабр)](http://habrahabr.ru/company/redmadrobot/blog/271269/#BuildConfig)

**Использование переменных**

Можно прописать переменные в корневом `build.gradle` для версий библиотек, sdkTools, compileSdk и т.п. [3. Используем переменные](http://habrahabr.ru/company/redmadrobot/blog/271269/#Variables)

[**5. Уменьшаем количество конфигураций ресурсов**](http://habrahabr.ru/company/redmadrobot/blog/271269/#Resources) Например чтобы Google Play Services библиотека не подтягивала с собой языки, которое ваше приложение не использует. Тес самым можно уменьшить вес apk.

### Speed Up Gradle
from [here](http://geek.moneylover.me/android-studio-eliminate-shutter-n-lag/) and [here](http://habrahabr.ru/company/redmadrobot/blog/271269/) and [here](https://medium.com/@cesarmcferreira/speeding-up-gradle-builds-619c442113cb#.iqqy7mqbe)

First, go to Settings/Compiler and check everything, except for the 2nd option Make project automatically. 

Next, add the following lines to gradle.properties in your project directory:
```groovy
org.gradle.daemon=true
org.gradle.jvmargs=-Xmx2560m -XX:MaxPermSize=512m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.configureondemand=true
```

```groovy
//If you want to skip the lint check permanently from your incremental builds you can add this to your build.gradle:
tasks.whenTaskAdded { task ->
    if (task.name.equals("lint")) {
        task.enabled = false
    }
}
```


### Notes
* Файлы `gradlew` и `graslew.bat` являются скриптами, которые запускают обёртки на операционных системах семейств `*nix` и `Windows` соответственно.

* –`daemon` Каждый раз, когда мы запускаем билд, больше всего расходов идёт на то, чтобы градл проинициализировал себя. Но мы можем попросить градл, чтобы он держал себя в памяти  и каждый вызов из командной строки будет переиспользовать ту версию градла, которая находится в памяти.

* Путь gradle home на Mac:
`/Applications/Android Studio.app/plugins/gradle`


* Для того, чтобы добавить проектную библиотеку собранную на gradle обычным способом к не gradle проекту.
То нужно делать все как обычно, но импортировать не всю папку библиотеки, а только папку `main`

* Manifest entries. The build system enables you to specify values for some elements of the manifest file in the build configuration. These new values override the existing values in the manifest file. This is useful if you want to generate multiple APKs for your project where each of them has a different package name, minimum SDK version, or target SDK version.

* After you build the project, the output APK for the app module is located in app/build/apk/, and the output AAR for the lib module is located in lib/build/libs/.



### Problems
1. `NoClassDefFoundError`

* По поводу добавления `jar` библиотеки: 
* Проблема: при запуске проекта: `NoClassDefFoundError`
* Решил: команды в Terminal: 
* `....MyAppProject> gradlew clean` 
* `....MyAppProject> gradlew build`

2. [where find jdk 7  on Mac (Android L required jdk 7)](http://stackoverflow.com/questions/6267392/how-do-i-use-jdk-7-on-mac-osx)
Look in /Library/Java/JavaVirtualMachines (not /System) (Not System Library!!!)

3.
```xml
Error:Gradle version 1.10 is required. Current version is 2.0. If using the gradle wrapper, try editing the distributionUrl in /Users/SmartCode/Documents/SCprojects/UnfoAndroid/Unfo/gradle/wrapper/gradle-wrapper.properties to gradle-1.10-all.zip.
``` 

**И прочая куча непонятной херни творится, которая решается взаимной подборкой версий gradle 
в файле gradle-wrapper.properties (если нет, то я создал) и версией android плагина в build.gradle проекта**
Кроме того в окне gradle settings IDE  (не файле settings.gradle ) нужно выбрать не локальную, а именно чтоб wrapper использовался
(собственно это и рекомендует  AndroidStudio)

**Problem красные java файлы** решается все так же, подбором версий gradle

4. 
Была такая проблема, когдав одном layout'е были элементы с одинаковыми id
```groovy
Fix the issues identified by lint, or add the following to your build script to proceed with errors:
...
android {
    lintOptions {
        abortOnError false
    }
}
...
```

### Library publishing
* [Публикация Android библиотеки в jCenter](http://habrahabr.ru/post/266801/)
* https://github.com/chrisbanes/gradle-mvn-push
* http://stackoverflow.com/questions/28662348/how-to-add-a-github-library-to-gradle
* https://www.virag.si/2015/01/publishing-gradle-android-library-to-jcenter/
* http://inthecheesefactory.com/blog/how-to-upload-library-to-jcenter-maven-central-as-dependency/en
* http://zserge.com/blog/gradle-maven-publish.html


### Templates

* [Custom project in android studio](http://www.i-programmer.info/projects/215-mobile/6843-custom-projects-in-android-studio.html)
* [Хабр: Android IDE Template Format](http://habrahabr.ru/post/274959/)
* [Хабр: Тотальная шаблонизация](http://habrahabr.ru/company/redmadrobot/blog/274897/)
