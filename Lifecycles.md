[Lifecycles](https://developer.android.com/topic/libraries/architecture/lifecycle) is an Architecture component, Lifecycle-aware components perform actions in response to a change in the lifecycle status of another component, such as activities and fragments. These components help you produce better-organized, and often lighter-weight code, that is easier to maintain  
### Implement
```java
public class MyObserver implements LifecycleObserver {
    public void setLifecycle(Lifecycle lifecycle) {
        lifecycle.addObserver(this);
    }

    @OnLifecycleEvent(Lifecycle.Event.ON_RESUME)
    public void connectListener() {
        //Do the work
    }

    @OnLifecycleEvent(Lifecycle.Event.ON_PAUSE)
    public void disconnectListener() {
        //Stop the work
    }
}
```
Then onCreate
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    MyObserver observer = new MyObserver();
    observer. setLifecycle(getLifecycle());
}
```