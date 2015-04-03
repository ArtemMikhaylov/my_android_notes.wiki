DOUNBANGO/imsdroid open source рабочее видео

https://code.google.com/p/imsdroid/

Для проекта привязывается одна проектная библиотека (android-ngn-stack), которая так же содержит в себе simple-xml jar библиотеку

проект собран на eclipse, на AndroidStudio самостоятельно хрен портируешь походу.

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