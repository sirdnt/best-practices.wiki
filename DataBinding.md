## Build environment
```
android {
    ...
    dataBinding {
        enabled = true
    }
}
```
## Expressions  
Root view should be \<layout\> tag, variables should be inside \<data> tag
```xaml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
   <data>
       <variable name="user" type="com.example.User"/>
       ...
       <import type="com.example.MyViewModel" />
       <variable name="model" type="MyViewModel" />
   </data>
   ...
</layout>
```
## Binding data
A binding class is generated for each layout file, the layout filename is *activity_main.xml* so the corresponding generated class is **ActivityMainBinding**
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
   super.onCreate(savedInstanceState);
   ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
   User user = new User("Test", "User");
   binding.setUser(user);
}
```
For fragment
```java
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        mBinding = DataBindingUtil.inflate(inflater, R.layout.fragment, container, false);
        ...
        return mBinding.getRoot();
    }
```

## [Expression language](https://developer.android.com/topic/libraries/data-binding/expressions#expression_language)  
#### Example
```xaml
android:text="@{String.valueOf(index + 1)}"
android:visibility="@{age > 13 ? View.GONE : View.VISIBLE}"
android:transitionName='@{"image_" + id}'
android:text="@{user.displayName ?? user.lastName}"//handling null
```
*Generated data binding code automatically checks for null values and avoid null pointer exceptions*

#### Collection:
```xaml
<data>
    <import type="android.util.SparseArray"/>
    <import type="java.util.Map"/>
    <import type="java.util.List"/>
    <variable name="list" type="List&lt;String>"/>
    <variable name="sparse" type="SparseArray&lt;String>"/>
    <variable name="map" type="Map&lt;String, String>"/>
    <variable name="index" type="int"/>
    <variable name="key" type="String"/>
</data>
…
android:text="@{list[index]}"
…
android:text="@{sparse[index]}"
…
android:text="@{map[key]}"
```

#### String literal (you can also use double qoutes or back quotes)
```xaml
android:text="@{map["firstName"]}"
android:text="@{map[`firstName`]}"
```
#### Resources
```xaml
android:padding="@{large? @dimen/largePadding : @dimen/smallPadding}"
```
#### Method reference
Read more [here](https://developer.android.com/topic/libraries/data-binding/expressions#method_references)