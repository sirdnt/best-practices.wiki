### Add dependencies
**app/build.gradle**
```gradle
implementation 'com.google.firebase:firebase-database:16.0.8'
implementation 'com.google.firebase:firebase-storage:16.0.8'
```

### implement
Reference to Database
```java
// Firebase instance variables
private DatabaseReference mFirebaseDatabaseReference;
```
#### Fetch data
onCreate()
```java
    //get the instance of Database
    mFirebaseDatabaseReference = FirebaseDatabase.getInstance().getReference();
    //create a parser which is use to parse response data to Entity
    SnapshotParser<Entity> parser = new SnapshotParser<Entity>() {
        @Override
        public Entity parseSnapshot(DataSnapshot dataSnapshot) {
            Entity entity = dataSnapshot.getValue(Entity.class);
            if (entity != null) {
                entity.setId(dataSnapshot.getKey());
            }
            return entity;
        }
    };
```
Create query for 'messages' table
```java
public static final String MESSAGES_CHILD = "messages";
...
DatabaseReference messagesRef = mFirebaseDatabaseReference.child(MESSAGES_CHILD);
```
Create FirebaseRecyclerOptions use for FirebaseRecyclerAdapter (RecyclerView.Adapter) which is listens to a Firebase query
```java
FirebaseRecyclerOptions<FriendlyMessage> options = new FirebaseRecyclerOptions.Builder<FriendlyMessage>()
                        .setQuery(messagesRef, parser)
                        .build();

mFirebaseAdapter = new FirebaseRecyclerAdapter<FriendlyMessage, MessageViewHolder>(options) {
    @Override
    protected void onBindViewHolder(@NonNull MessageViewHolder messageViewHolder, int i, @NonNull FriendlyMessage friendlyMessage) {

    }

    @NonNull
    @Override
    public MessageViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        return null;
    }
};
```
#### How to read data once
Use the addListenerForSingleValueEvent() method to simplify this scenario: it triggers once and then does not trigger again

#### Post data (Write data)
```java
public static final String MESSAGES_CHILD = "messages";
...
DatabaseReference messagesRef = mFirebaseDatabaseReference.child(MESSAGES_CHILD);

FriendlyMessage friendlyMessage = new 
               FriendlyMessage(mMessageEditText.getText().toString(),
                               mUsername,
                               mPhotoUrl,
                               null /* no image */);
mFirebaseDatabaseReference.child(MESSAGES_CHILD)
               .push().setValue(friendlyMessage);
```

#### Update
Sample social app has a Post entity like this
```java
@IgnoreExtraProperties
public class Post {

    public String uid;
    public String author;
    public String title;
    public String body;
    public int starCount = 0;
    public Map<String, Boolean> stars = new HashMap<>();

    public Post() {
        // Default constructor required for calls to DataSnapshot.getValue(Post.class)
    }

    public Post(String uid, String author, String title, String body) {
        this.uid = uid;
        this.author = author;
        this.title = title;
        this.body = body;
    }

    @Exclude
    public Map<String, Object> toMap() {
        HashMap<String, Object> result = new HashMap<>();
        result.put("uid", uid);
        result.put("author", author);
        result.put("title", title);
        result.put("body", body);
        result.put("starCount", starCount);
        result.put("stars", stars);

        return result;
    }

}
```
To create a post and simultaneously update it to the recent activity feed and the posting user's activity feed, the blogging application uses code like this:
```java
private void writeNewPost(String userId, String username, String title, String body) {
    // Create new post at /user-posts/$userid/$postid and at
    // /posts/$postid simultaneously
    String key = mDatabase.child("posts").push().getKey();
    Post post = new Post(userId, username, title, body);
    Map<String, Object> postValues = post.toMap();

    Map<String, Object> childUpdates = new HashMap<>();
    childUpdates.put("/posts/" + key, postValues);
    childUpdates.put("/user-posts/" + userId + "/" + key, postValues);

    mDatabase.updateChildren(childUpdates);
}
```
_This example uses `push()` to create a post in the node containing posts for all users at `/posts/$postid` and simultaneously retrieve the key with `getKey()`. The key can then be used to create a second entry in the user's posts at `/user-posts/$userid/$postid`._

#### Delete
The simplest way to delete data is to call `removeValue()`.  
Can also delete by `setValue(null)` or `updateChildren(null)`.  
Can use this technique with `updateChildren()` to delete multiple children in a single API call.  

#### Save data as transactions
When working with data that could be corrupted by concurrent modifications
[see more](https://firebase.google.com/docs/database/android/read-and-write)