https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html

**Possible Error:**
`No signature of method: com.android.build.gradle.AppPlugin.getNdkFolder() is applicable for argument types: () values: []`

**Solution**
change this
```groovy
def ndkDir = project.plugins.findPlugin('com.android.application').getNdkFolder()
```
to this
```groovy
def ndkDir = plugins.getPlugin('com.android.application').sdkHandler.getNdkFolder()
```