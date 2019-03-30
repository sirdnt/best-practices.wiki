## Create console project
* Go to [console](https://console.firebase.google.com/)
* Create new project and set it's name : "ProjectName"
### Connect with android
* From overview click "**Add Firebase to your Android app**"
* Enter android package name "com.my.example"
* Enter sha1 generate by keystore command: 
```bash
keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore -list -v -storepass android
```
### Add google-services.json file to your app
After adding the package name and SHA1 and selecting **Continue**, your browser automatically downloads Firebase metadata for your app. Copy the google-services.json file into the **_app_** directory in your project.

### Add google-services plugin to your app
```gradle
apply plugin: 'com.google.gms.google-services'
```
_To be sure that all dependencies are available to your app, you should sync your project with gradle files at this point. Select **Sync Project with Gradle Files** from the Android Studio toolbar._

## Gradle
...

## Authentication

### Firebase Realtime Database Rules
Goto rules tab and define rules by json
```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```
see more [security documentation.](https://firebase.google.com/docs/database/security/quickstart)

### Configure Authentication APIs
1. Navigate to the Firebase console and select your project
2. Select Authentication
3. Select the Sign In Method tab
4. Toggle the Google switch to enabled (blue)
5. Press Save on the resulting dialog

### Add Firebase Auth dependency
app/build.gradle
```gradle
implementation 'com.google.firebase:firebase-auth:15.0.0'
```

### Coding
#### Check for current user 
Check before do any query
```java
// Initialize Firebase Auth
mFirebaseAuth = FirebaseAuth.getInstance();
mFirebaseUser = mFirebaseAuth.getCurrentUser();
if (mFirebaseUser == null) {
    // Not signed in, launch the Sign In activity
    startActivity(new Intent(this, SignInActivity.class));
    finish();
    return;
} else {
    mUsername = mFirebaseUser.getDisplayName();
    if (mFirebaseUser.getPhotoUrl() != null) {
        mPhotoUrl = mFirebaseUser.getPhotoUrl().toString();
    }
}
```

Handle sign out usually when user select sign out menu onOptionsItemSelected()
```java
    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.sign_out_menu:
                mFirebaseAuth.signOut();
                Auth.GoogleSignInApi.signOut(mGoogleApiClient);
                mUsername = ANONYMOUS;
                startActivity(new Intent(this, SignInActivity.class));
                finish();
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }
```

Implement sign in
```java
// Firebase instance variables
private FirebaseAuth mFirebaseAuth;
```
then init **FirebaseAuth** onCreate()
```java
// Initialize FirebaseAuth
mFirebaseAuth = FirebaseAuth.getInstance();
```
do sign in   
Google sign in: 
```java
private void signIn() {
    Intent signInIntent = Auth.GoogleSignInApi.getSignInIntent(mGoogleApiClient);
    startActivityForResult(signInIntent, RC_SIGN_IN);
}
```
Above code will start a sign in dialog then handle result by method onActivityResult()
```java
@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    // Result returned from launching the Intent from GoogleSignInApi.getSignInIntent(...);
    if (requestCode == RC_SIGN_IN) {
        GoogleSignInResult result = Auth.GoogleSignInApi.getSignInResultFromIntent(data);
        if (result.isSuccess()) {
            // Google Sign-In was successful, authenticate with Firebase
            GoogleSignInAccount account = result.getSignInAccount();
            firebaseAuthWithGoogle(account);
        } else {
            // Google Sign-In failed
            Log.e(TAG, "Google Sign-In failed.");
        }
    }
}
```

Add the required firebaseAuthWithGoogle method to authenticate with the signed in Google account:
```java
private void firebaseAuthWithGoogle(GoogleSignInAccount acct) {
    Log.d(TAG, "firebaseAuthWithGooogle:" + acct.getId());
    AuthCredential credential = GoogleAuthProvider.getCredential(acct.getIdToken(), null);
    mFirebaseAuth.signInWithCredential(credential)
            .addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                @Override
                public void onComplete(@NonNull Task<AuthResult> task) {
                    Log.d(TAG, "signInWithCredential:onComplete:" + task.isSuccessful());

                    // If sign in fails, display a message to the user. If sign in succeeds
                    // the auth state listener will be notified and logic to handle the
                    // signed in user can be handled in the listener.
                    if (!task.isSuccessful()) {
                        Log.w(TAG, "signInWithCredential", task.getException());
                        Toast.makeText(SignInActivity.this, "Authentication failed.",
                                Toast.LENGTH_SHORT).show();
                    } else {
                        startActivity(new Intent(SignInActivity.this, MainActivity.class));
                        finish();
                    }
                }
            });
}
```