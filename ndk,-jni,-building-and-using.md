https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html

**Possible Error:**
`No signature of method: com.android.build.gradle.AppPlugin.getNdkFolder() is applicable for argument types: () values: []`

```groovy
//заменить данную строку
def ndkDir = project.plugins.findPlugin('com.android.application').getNdkFolder()
//на следующую
def ndkDir = plugins.getPlugin('com.android.application').sdkHandler.getNdkFolder()
```
