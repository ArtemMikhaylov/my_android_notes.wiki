**References**
* [Using custom Android.mk with Gradle](http://blog.gaku.net/ndk/)
* https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html
* [Шифрование и расшифровка — обращение к API OpenSSL с помощью вызовов JNI](http://habrahabr.ru/company/intel/blog/255525/)
* [Удобоваримый вызов Java методов из нативного кода](http://habrahabr.ru/post/258707/)
* [NDK c полпинка](http://habrahabr.ru/company/redmadrobot/blog/265117/)
* [COMPILING AND USING A C++ LIBRARY ON ANDROID WITH ANDROID STUDIO](http://kvurd.com/blog/compiling-a-cpp-library-for-android-with-android-studio/)

### Problems of Building

**1) приложение билдится, но не запускается. Чтобы понять в чем причина, следует использовать**
`gradlew.bat clean` ,  `gradlew.bat build` , `gradlew.bat build --stacktrace`, etc

**2) OException: CreateProcess error=193**

Решилась заменой `ndk-build` в `app build.gradle` (кусок кода ниже) на `ndk-build.cmd`

[Stackoverflow](http://stackoverflow.com/questions/10487353/run-ndk-build-from-ant) : " ...That should notify windows the "ndk-build" is runnable."

```groovy
// Build native code using mk files like on Eclipse
task ndkBuild(type: Exec, description: 'Compile JNI source via NDK') {
    def ndkDir = project.plugins.findPlugin('com.android.application').getNdkFolder()
    println(project.plugins.findPlugin('com.android.application').getNdkFolder())

    commandLine "$ndkDir/ndk-build.cmd",
            'NDK_PROJECT_PATH=build',
            'APP_BUILD_SCRIPT=src/main/jni/Android.mk',
            'NDK_APPLICATION_MK=src/main/jni/Application.mk'
```


**3) error**
`No signature of method: com.android.build.gradle.AppPlugin.getNdkFolder() is applicable for argument types: () values: []`

```groovy
//заменить данную строку
def ndkDir = project.plugins.findPlugin('com.android.application').getNdkFolder()
//на следующую
def ndkDir = plugins.getPlugin('com.android.application').sdkHandler.getNdkFolder()
```


### Other links
* [Пишем ARP Spoofer под Android. Разработка Root инструментов под Android](http://habrahabr.ru/post/253321/)