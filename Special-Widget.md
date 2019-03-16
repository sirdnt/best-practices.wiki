## [Chronometer](https://developer.android.com/reference/android/widget/Chronometer)
Class that implements a simple timer. It extend from TextView, usage:
```java
Chronometer chronometer = findViewById(R.id.chronometer);
long startTime = SystemClock.elapsedRealtime();
chronometer.setBase(startTime);
chronometer.start();
```