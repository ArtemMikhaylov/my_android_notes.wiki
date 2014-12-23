**Page Navigation**


### Application


### use finish() instead onBackPressed()
SourceCode, Activity class
```java
public void onBackPressed() {
     finish();
}
```

if you realize go to privious activity through call `onBackpressed()`, it might throw IlligalStateException if activity notStarted state at this moment. To avoid exception, use `finish()` instead.


