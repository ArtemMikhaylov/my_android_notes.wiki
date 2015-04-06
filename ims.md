DOUNBANGO/imsdroid open source рабочее видео

https://code.google.com/p/imsdroid/

Для проекта привязывается одна проектная библиотека (android-ngn-stack), которая так же содержит в себе simple-xml jar библиотеку

проект собран на eclipse, на AndroidStudio самостоятельно хрен портируешь походу.

Проект имеет один android.app.Service, объявленный в манифесте
```xml
<service android:name=".NativeService"></service>
```
Все остальные классы ***Service в проекте, не являются android.app.Service, а просто так называются
Это сервисы которые "cоздаются/хостятся/стартуются" в Engine, и ScreenService. NativeService так же стартуется 
в Engine (а так же из BOOT_COMPLETE ресивера)
```java
success &= getConfigurationService().start();
		success &= getStorageService().start();
		success &= getNetworkService().start();
		success &= getHttpClientService().start();
		success &= getHistoryService().start();
		success &= getContactService().start();
		success &= getSipService().start();
		success &= getSoundService().start();
		
		if(success){
			success &= getHistoryService().load();
			/* success &=*/ getContactService().load();
			
			NgnApplication.getContext().startService(
					new Intent(NgnApplication.getContext(), getNativeServiceClass()));
```






В android-ngn-stack есть класс org.doubango.tinyWRAP.SipStack который общается с tinyWRAPJNI , там jni native методы.  Судя по всему весь пакет org.doubango.tinyWRAP сгенерирован автоматически с помощью 

http://www.swig.org/ - SWIG is a software development tool that connects programs written in C and C++ with a variety of high-level programming languages… , Java including Android, ...


В библиотеке от SipStack наследуется
org.doubango.ngn.sip.NgnSipStack   ( * SIP/IMS Stack)
```java
public class NgnSipStack extends SipStack{

	public enum STACK_STATE {
	     NONE, STARTING, STARTED, STOPPING, STOPPED, DISCONNECTED
	}
...
/**
	 * Creates new SIP/IMS Stack. You should use
	 * @param callback
	 * @param realmUri
	 * @param impiUri
	 * @param impuUri
	 */
	public NgnSipStack(SipCallback callback, String realmUri, String impiUri, String impuUri){
		super(callback, realmUri, impiUri, impuUri);
...
```
В библиотеке есть класс NgnSipSession который в конструктор принимает NgnSipStack
```java
/**
 * Abstract class defining a SIP Session (Registration, Subscription, Publication, Call, ...)
 */
public abstract class NgnSipSession extends NgnObservableObject...
...
public enum ConnectionState{
        NONE,
        CONNECTING,
        CONNECTED,
        TERMINATING,
        TERMINATED,
    }
...
/**
     * Creates new SIP session
     * @param sipStack the sip stack to use to create the session
     */
    protected NgnSipSession(NgnSipStack sipStack){
        mSipStack = sipStack;
        mOutgoing = false;
        mConnectionState = ConnectionState.NONE;
        /* init must be called by the child class after session_create() */
        /* this.init(); */
    }
...
```
Далее в библиотеке
```java
/**
 * Generic INVITE session. Could be either audio/video or MSRP session.
 * This is an abstract class and you should only used it if you want to define
 * you own session.
 */
public abstract class NgnInviteSession extends NgnSipSession{
```
Далее в библиотеке
```java
/**
 * Audio/Video call session
 */
public class NgnAVSession extends NgnInviteSession{
... 
содержит множество методов типа:
/**
     * Places an audio/video call. Event if the NGN engine supports multi-line calls it's recommended
     * to check that there is no active call before trying to make new one. You can use @ref hasActiveSession()
     * function to check there is already an active audio/video session. Putting the current active active call
     * in hold before placing the new one could also be a recommended solution.
     * @param remoteUri the remote party uri. Could be a SIP/TEL uri, nomadic number, MSISDN number, ...
     * example: sip:test@doubango.org, tel:+33600000000, 78888667, ...
     * @param sipStack the SIP/IMS stack to use
     * @return true if the call has been successfully placed and false otherwise
     * @sa @ref createOutgoingSession() @ref makeAudioCall()
     */
    public static boolean makeAudioVideoCall(String remoteUri, NgnSipStack sipStack){
    	NgnAVSession avSession = NgnAVSession.createOutgoingSession(sipStack, NgnMediaType.AudioVideo);
    	return avSession.makeCall(NgnUriUtils.makeValidSipUri(remoteUri));
    }
```

В самом приложении в качестве главного Activity Используется ActivityGroup
A screen that contains and runs multiple embedded activities.

This class was deprecated in API level 13.
Use the new Fragment and FragmentManager APIs instead; these are also available on older platforms through the Android compatibility package.


Далее в библиотеке
org.doubango.ngn.NgnEngine
```java
/**
 * Next Generation Network Engine.
 * This is the main entry point to have access to all services (SIP, XCAP, MSRP, History, ...).
 * Anywhere in the code you can get an instance of the engine by calling @ref getInstance() function.
 */
public class NgnEngine { 
...
хост содержит ссылку на главное активити

и все сервисы, запускает и остонавливает их
protected INgnConfigurationService mConfigurationService;
	protected INgnStorageService mStorageService;
	protected INgnNetworkService mNetworkService;
	protected INgnHttpClientService mHttpClientService;
	protected INgnContactService mContactService;
	protected INgnHistoryService mHistoryService;
	protected INgnSipService mSipService;
	protected INgnSoundService mSoundService;
```

В самом приложении есть наследник этого класса
```java
public class Engine extends NgnEngine{
...

по мимо всего прочего предоставляет досуп к объекту ScreenService в приложении
public IScreenService getScreenService(){
		if(mScreenService == null){
			mScreenService = new ScreenService();
		}
		return mScreenService;
	}
```

Скорее всего ScreenService отвечает за смену activity в классе Main(ActivityGroup)


В самом приложении в package org.doubango.imsdroid.Screens; содержатся все "Экраны", наследники BaseScreen, который в свою очередь наследует Activity.


NativeService единственный в проекте  android.app.Service , который работает постоянно.

В onStart он регистрирует в себе ресивер с экшанами
```java
intentFilter.addAction(NgnRegistrationEventArgs.ACTION_REGISTRATION_EVENT);
		intentFilter.addAction(NgnInviteEventArgs.ACTION_INVITE_EVENT);
		intentFilter.addAction(NgnMessagingEventArgs.ACTION_MESSAGING_EVENT);
		intentFilter.addAction(NgnMsrpEventArgs.ACTION_MSRP_EVENT);
		registerReceiver(mBroadcastReceiver, intentFilter);
```
Этот broadcast ловит события связанные с регистрацией, и входящим аудио/видио вызовом, как раз то, что нужно, и другие.
