## [Speech](https://github.com/gotev/android-speech)
Speech to text and text to speech library
### Gradle
```
implementation 'net.gotev:speech:1.4.0'
```
### Implement
#### Text to speech
```java
Speech.getInstance().say("say something");
```
```java
Speech.getInstance().say("say something", callback);
```
#### Speech to text
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    Speech.init(this, getPackageName());
    int[] colors = {
         ContextCompat.getColor(this, android.R.color.holo_orange_light),
         ContextCompat.getColor(this, android.R.color.darker_gray),
         ContextCompat.getColor(this, android.R.color.holo_orange_dark),
         ContextCompat.getColor(this, android.R.color.black),
         ContextCompat.getColor(this, android.R.color.holo_red_dark)
    };
    mBinding.speechProgress.setColors(colors);
    int[] heights = {30, 40, 50, 40, 30};
    mBinding.speechProgress.setBarMaxHeightsInDp(heights);
}
```
```java
    private void startListening() {
        if (Speech.getInstance().isListening()) {
            Speech.getInstance().stopListening();
        } else {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO) == PackageManager.PERMISSION_GRANTED) {
                onRecordAudioPermissionGranted();
            } else {
                ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.RECORD_AUDIO}, PERMISSIONS_REQUEST);
            }
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        if (requestCode != PERMISSIONS_REQUEST) {
            super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        } else {
            if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // permission was granted, yay!
                onRecordAudioPermissionGranted();
            } else {
                // permission denied
                Snackbar.make(mBinding.constraintLayout, getString(R.string.permission_microphone_required), Snackbar.LENGTH_LONG)
                        .show();
            }
        }
    }

    private void onRecordAudioPermissionGranted() {
        mBinding.speechProgressContainer.setVisibility(View.VISIBLE);

        try {
            Speech.getInstance().stopTextToSpeech();
            Speech.getInstance().startListening(mBinding.speechProgress, MainActivity.this);

        } catch (SpeechRecognitionNotAvailable exc) {
            showSpeechNotSupportedDialog();

        } catch (GoogleVoiceTypingDisabledException exc) {
            showEnableGoogleVoiceTyping();
        }
    }

    @Override
    public void onStartOfSpeech() {
        Log.d(TAG, "onStartOfSpeech");
    }

    @Override
    public void onSpeechRmsChanged(float value) {
        Log.d(TAG, "onSpeechRmsChanged: ");
    }

    @Override
    public void onSpeechPartialResults(List<String> results) {
        Log.d(TAG, "onSpeechPartialResults: ");
    }

    @Override
    public void onSpeechResult(String result) {
        mBinding.speechProgressContainer.setVisibility(View.GONE);
        Log.d(TAG, "onSpeechResult: " + result);
    }

    private void showSpeechNotSupportedDialog() {
        DialogInterface.OnClickListener dialogClickListener = new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                switch (which){
                    case DialogInterface.BUTTON_POSITIVE:
                        SpeechUtil.redirectUserToGoogleAppOnPlayStore(MainActivity.this);
                        break;

                    case DialogInterface.BUTTON_NEGATIVE:
                        break;
                }
            }
        };

        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setMessage(R.string.speech_not_available)
                .setCancelable(false)
                .setPositiveButton(R.string.yes, dialogClickListener)
                .setNegativeButton(R.string.no, dialogClickListener)
                .show();
    }

    private void showEnableGoogleVoiceTyping() {
        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setMessage(R.string.enable_google_voice_typing)
                .setCancelable(false)
                .setPositiveButton(R.string.yes, new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialogInterface, int i) {
                        // do nothing
                    }
                })
                .show();
    }
```
string.xml
```xml
<string name="yes">yes</string>
<string name="no">no</string>
<string name="speech_not_available">Speech recognition is not available on this device. Do you want to install Google app to have speech recognition?</string>
<string name="enable_google_voice_typing">Please enable Google Voice Typing to use speech recognition!</string>
<string name="permission_microphone_required">You need to grant the permission to use the microphone</string>
```