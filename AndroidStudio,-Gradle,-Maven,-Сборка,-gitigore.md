**See Also**
* [Keytool, Authorisation](https://github.com/ArtemMikhaylov/my/wiki/Keytool,-Authorisation)
* [Tools, Debug, SourceTree, Git, DDMS](https://github.com/ArtemMikhaylov/my/wiki/Tools,-Debug,-SourceTree,-Git,-DDMS)

**Page navigation**
* [Android Studio](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-Maven,-%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0,-gitigore#android-studio)
* [Gitignore](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-Maven,-%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0,-gitigore#gitignore)
* [Gradle](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-Maven,-%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0,-gitigore#gradle)
* [Library publishing](https://github.com/ArtemMikhaylov/my_android_notes/wiki/AndroidStudio,-Gradle,-Maven,-%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0,-gitigore#library-publishing)

**Links**
* [Building Your Project with Gradle ANDROID DEVELOPERS](http://developer.android.com/sdk/installing/studio-build.html)
* [GitHub Android-Gradle-Examples](https://github.com/Goddchen/Android-Gradle-Examples)
* [http://developer.alexanderklimov.ru/android/theory/gradle.php](Klimov gradle)
* [Подробно о задачах Gradle](http://habrahabr.ru/post/167227/)
* [git ignore](http://stackoverflow.com/questions/16736856/what-should-be-in-my-gitignore-for-an-android-studio-project)
* [Публикация Android библиотеки в jCenter](http://habrahabr.ru/post/266801/)
* [Разносим общий функционал приложений и конфигурации Gradle в отдельные модули](http://habrahabr.ru/post/267311/)
* [Методы лечения различных ошибок в Android Studio при разработке проекта](http://habrahabr.ru/post/270479/)

### Android Studio 

* [Eliminate Lags & Stutters in Android Studio](http://geek.moneylover.me/android-studio-eliminate-shutter-n-lag/)

Note: instead of changing default values in default config file. It's better to create your own with the same name, and put it to %USER_PROFILE%/.AndroidStudio1.4  folder, and overwrite only values you want. (just copy studio64.exe.vmoptions and remove all strings you don't want overwrite)



* [как удалить проект полностью](http://www.youtube.com/watch?v=lvFCRl_zxsw)

**Не видит ресурсы, generated problem, после изменения пакета, папка build problem**

**КРОЧЕ ВАЖНО, что среда не будет видеть ресурсы пока gradle не пройдет успешно синхронизацию (возможно каких то ресурсов просто не хватает)**


* http://stackoverflow.com/questions/17893372/error-building-project-in-android-studio-error-no-resource-found-that-matches

В особо тяжелых случаях можно попробовать:

Alright, so after fussing with the rebuild for hours trying different methods (renaming particular files [i.e. those with the problems], rebuilding the app after renaming folders inside the build folder, etc) I finally decided that I would go to the source of the problem and see if it worked like other IDE's. Indeed it did, this is how I performed the fix:

Find the location of the problem - For me, all four of the errors I had were inside the 'build' folder of the project.
Close any open instances of the project
While the project is closed, rename this folder from windows explorer (or other if youre using a different OS) (i.e. If the folders name is "build", rename it to "build.old")
Open the project once more
Go to Build > Rebuild Project
You should not have any issues doing this, like I did.


### Если не видно устройство

то нужно во-первых, чтоб были настройки разработчика на нем. А во-вторых нужен драйвер под каждое устройство. Можно попросить windows сделать поиск драйвера в интернете [см здесь](http://developer.android.com/tools/extras/oem-usb.html).  

При этом на телефоне возможно будет необходимо выбрать тип соединения, позволяющий взаимодействие, установку программ, при подключении USB (а не зарядка, например). При этом телефон может попасть в Диспетчер устройств-> переносные устройства
 
### Gitignore

КОРОЧ, GITIGNORE сразу запиливать нужно, при первом же коммите, а то потом капец

[создание .gitignore на windows](http://fkn.ktu10.com/?q=node/4049)

Если .gitignore уже создан, то его можно открыть в AndroidStudio (открывальщик видит файл)

### Gradle
* [Android разработка — Gradle JarJar plugin](http://habrahabr.ru/company/tcsbank/blog/260707/)


* `build.gradle` - в корневой папке проекта. Особого интереса он для нас не представляет(Klimov)(?).

Exemple from ASNETutorial
```groovy
// Top-level build file where you can add configuration options common to all sub-projects/modules.

buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:0.12.2'

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        jcenter()
    }
}
```

* `build.gradle` в папке модуля (здесь можно добавить всего одну волшебную строчку и нужная библиотека сама скачается из интернета и установится в проекте. Красота!)

Exemple from Android Developers
```groovy
apply plugin: 'android'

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
            runProguard true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), \
            'proguard-rules.txt'
        }
    }
}

dependencies {
    compile project(":lib")
    compile 'com.android.support:appcompat-v7:19.0.1'
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
```

Example from ASNETutorial
```groovy
apply plugin: 'com.android.application'

android {
    compileSdkVersion 19
    buildToolsVersion "20.0.0"

    defaultConfig {
        applicationId "com.github.gorbin.asnetutorial" //полное имя пакета
        minSdkVersion 10
        targetSdkVersion 19
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            runProguard false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    compile 'com.android.support:appcompat-v7:20.0.0'
    compile 'com.github.asne:asne-facebook:0.2.1'
    compile 'com.github.asne:asne-linkedin:0.2.1'
    compile 'com.github.asne:asne-twitter:0.2.1'
}
``` 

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
Подключение библиотеки происходит одной строчкой. Например, нужно добавить библиотеку Picasso:
```groovy
dependencies {
    compile 'com.squareup.picasso:picasso:2.3.2'
}
```
Далее включаете синхронизацию и через несколько секунд в папке появляется нужная библиотека, готовая к использованию. Сама библиотека скачивается с специального хранилища-репозитория Maven Central. Раньше в студии явно указывалось на использование Maven. (Сейчас я такого блока не вижу, но пример работает.)
```groovy
repositories {
    mavenCentral()
}
```

**Все время работать с релизным ключом**
```groovy
    defaultConfig {
        applicationId "ru.happymexanik.barnabasfund"
        minSdkVersion 15
        targetSdkVersion 21
        versionCode 2
        versionName "1.0.1"
    }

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

### Exemples of Dependencies

ASNE googleplus
```groovy
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:20.0.0'
    compile('com.google.android.gms:play-services:4.3.23@aar') { exclude module: 'support-v4' }
    compile project(':ASNECore')
}
```
ASNE
```groovy
dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    compile 'com.android.support:appcompat-v7:19.+'  
    compile 'com.android.support:support-v4:19.+'
    compile project(':ASNECore')  //проектная библеотека в локальной папке в корне
    compile project(':twitter')
    compile project(':linkedin')
    compile project(':googleplus')
    compile project(':vk')
    compile project(':odnoklassniki')
    compile project(':facebook')
    compile project(':instagram')
}
```

* Файлы `gradlew` и `graslew.bat` являются скриптами, которые запускают обёртки на операционных системах семейств `*nix` и `Windows` соответственно.

### Settings.gradle
```groovy
include ':ASNE', ':ASNECore', ':googleplus', ':linkedin', ':odnoklassniki', ':twitter', ':vk', ':facebook', ':instagram'
``` 

[Signing settings](http://developer.android.com/sdk/installing/studio-build.html#configBuild)

### Notes

* Using the Gradle wrapper (instead of the local Gradle installation) ensures that you always run the version of Gradle defined in the properties file. To configure your project to use a newer version of Gradle, edit the properties file and specify the new version there.

**Файл gradle-wrapper.properties** (папка gradle -> папка wrapper)
```groovy
#Thu Sep 25 14:52:44 YEKT 2014
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=http\://services.gradle.org/distributions/gradle-2.0-all.zip
```

* –`daemon` Каждый раз, когда мы запускаем билд, больше всего расходов идёт на то, чтобы градл проинициализировал себя. Но мы можем попросить градл, чтобы он держал себя в памяти  и каждый вызов из командной строки будет переиспользовать ту версию градла, которая находится в памяти.

* Путь gradle home на Mac:
`/Applications/Android Studio.app/plugins/gradle`

* Для того, чтобы добавить проектную библиотеку собранную на gradle обычным способом к не gradle проекту.
То нужно делать все как обычно, но импортировать не всю папку библиотеки, а только папку `main`

* [Note: If you're developing with Android Studio, select and install the Android Support Repository item instead](https://developer.android.com/tools/support-library/setup.html)

* Manifest entries. The build system enables you to specify values for some elements of the manifest file in the build configuration. These new values override the existing values in the manifest file. This is useful if you want to generate multiple APKs for your project where each of them has a different package name, minimum SDK version, or target SDK version.

* After you build the project, the output APK for the app module is located in app/build/apk/, and the output AAR for the lib module is located in lib/build/libs/.

* [Build a release version](http://developer.android.com/sdk/installing/studio-build.html#creatingBuilding)



### Problems
1. `NoClassDefFoundError`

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

2. [where find jdk 7  on Mac (Android L required jdk 7)](http://stackoverflow.com/questions/6267392/how-do-i-use-jdk-7-on-mac-osx)
Look in /Library/Java/JavaVirtualMachines (not /System) (Not System Library!!!)

3.
```xml
Error:Gradle version 1.10 is required. Current version is 2.0. If using the gradle wrapper, try editing the distributionUrl in /Users/SmartCode/Documents/SCprojects/UnfoAndroid/Unfo/gradle/wrapper/gradle-wrapper.properties to gradle-1.10-all.zip.
``` 

**И прочая куча непонятной херни творится, которая решается взаимной подборкой версий gradle 
в файле gradle-wrapper.properties (если нет, то я создал) и в build.gradl проекта**
Кроме того в окне gradle settings IDE  (не файле settings.gradle ) нужно выбрать не локальную, а именно чтоб wrapper использовался
(собственно это и рекомендует  AndroidStudio)

For disision look first note

**Problem красные java файлы** решается все так же, подбором версий gradle

[Запуск gradlew команд из command line on mac](http://stackoverflow.com/questions/17028009/android-studio-build-clean)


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
* https://github.com/chrisbanes/gradle-mvn-push
* http://stackoverflow.com/questions/28662348/how-to-add-a-github-library-to-gradle
* https://www.virag.si/2015/01/publishing-gradle-android-library-to-jcenter/
* http://inthecheesefactory.com/blog/how-to-upload-library-to-jcenter-maven-central-as-dependency/en
* http://zserge.com/blog/gradle-maven-publish.html


### Templates

[Custom project in android studio](http://www.i-programmer.info/projects/215-mobile/6843-custom-projects-in-android-studio.html)