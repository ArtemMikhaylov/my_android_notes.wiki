### ResponseHandler
```java
public class GCMClientManager {
    ...  
	public static abstract class RegistrationCompletedHandler {
		public abstract void onSuccess(String registrationId, boolean isNewRegistration);
		public void onFailure(String ex) {
		    Log.e(TAG, ex);
		}
	}	
	...
	public void registerIfNeeded(final RegistrationCompletedHandler handler) {
             ...
             handler.onSuccess();
             ....
             handler.onFailure(ex);
             ...
	}
```
```java
gcmClientManager.registerIfNeeded(new GCMClientManager.RegistrationCompletedHandler() {
            @Override
            public void onSuccess(String registrationId, boolean isNewRegistration) {
                
            }
        });
```