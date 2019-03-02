## [ChatKit](https://github.com/stfalcon-studio/ChatKit)
### Install via gradle
`compile 'com.github.stfalcon:chatkit:0.3.3'`
### Implement
Chat main view:
```xaml
<com.stfalcon.chatkit.messages.MessagesList
   android:id="@+id/messagesList"
   android:layout_width="match_parent"
   android:layout_height="match_parent" />
```
Model:  
Create class User implement IUser  
Create class Message implement IMessage  
Adapter:
```java
mImageLoader = new ImageLoader() {
    @Override
    public void loadImage(ImageView imageView, @Nullable String url, @Nullable Object payload) {
        //Load image code place here with 3rd party glide or picasso
    }
};
mMessagesAdapter = new MessagesListAdapter<>("SenderID", mImageLoader);
```
Config for draw top to bottom chat content
```java
((LinearLayoutManager)mBinding.messagesView.getLayoutManager()).setStackFromEnd(true);
```
How to append a message
```java
mMessagesAdapter.addToStart(new Message("", user, "message",new Date()), true);
```