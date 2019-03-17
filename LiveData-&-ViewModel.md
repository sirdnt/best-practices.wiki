## [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
[LiveData](https://developer.android.com/reference/android/arch/lifecycle/LiveData.html) is an observable data holder class,  LiveData is lifecycle-aware see [lifecycle](https://github.com/sirdnt/best-practices/wiki/Lifecycles) also
### Why livedata
#### The advantages of using LiveData
* Ensures your UI matches your data state
* No memory leaks
* No crashes due to stopped activities
* No more manual lifecycle handling
* Always up to date data
* Proper configuration changes
* Sharing resources
### Implement
LiveData usually done in a ViewModel but we can also can be use anywhere
```java
    private MutableLiveData<String> result;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
         result = new MutableLiveData<String>();
         // Create the observer which updates the UI.
         final Observer<String> nameObserver = new Observer<String>() {
             @Override
             public void onChanged(@Nullable final String result) {
                 // Update the UI, in this case, a TextView.
                 mTextView.setText(result);
             }
        };
        // Observe the LiveData, passing in this activity as the LifecycleOwner and the observer.
        result.observe(this, nameObserver);
    }
    ...
    //some where when we need to update result
    private void calculateResult() {
        //do your business logic here
        result.setValue(calculatedResult);// this will cause all observers of this livedata calling their onChanged() so ui will be updated
        // use result.postValue(calculatedResult); instead of setValue if this method run on other thread to post data on UI thread
    }
     
```
### Merge multi livedata resource
Using [MediatorLiveData](https://developer.android.com/reference/android/arch/lifecycle/MediatorLiveData.html) class  
//TODO ...