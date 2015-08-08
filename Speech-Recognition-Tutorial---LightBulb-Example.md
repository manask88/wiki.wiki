This tutorial will guide you through the process to create a basic app where speech can be used to trigger events. In this case, we’ll build a light bulb app where a user can use his voice to change the light bulb color or change its visibility.

## App

Let's build an Android app step by step. The app will do the following:

<img src="http://i.imgur.com/HLaBJhV.png" alt="Screen Demo" width="700" />
1. Show a camera preview image
2. Wait for a user to say a predefined keyword. The keyword will be recognized by the PocketSphinx Speech Recognition API.
3. If the keyword is recognized, the Google Speech Recognition API will capture the user’s voice command.
4. If the user’s voice command is recognized by the app, then the appropriate action will be taken.


To do this, we can organize the different components into the following objects:

1. Pocket Sphinx Client - An on-device Speech Recognition API, it will trigger the Google Speech API
2. Google Speech Api - A cloud-based Speech Recognition. It will be triggered by Pocket Sphinx.
3. Camera Client - Responsible to manage the phone camera: open up a preview and take pictures.

<img src="http://i.imgur.com/WKLGDds.png" alt="Architecture" width="700" />


The full source code for this app can be [downloaded here](https://github.com/manask88/speechrecognitiondemoapp) for review as well.


## Tutorial

Some requirements before you start the tutorial:

1. Access to a real Android device
2. Have Android Studio installed (Instructions and source code is directed to Android Studio)
3. Have a Unix environment (sorry Windows users, you will have to get PocketSphinx for Windows at your own risk)
4. Have a file manager app such as [File Manager] (https://play.google.com/store/apps/details?id=com.rhmsoft.fm&hl=en) or [ES File Explorer] (https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=en) to verify if a picture has been taken


Get the camera client source code. It can be [downloaded here](https://github.com/manask88/cameraexample).

Since the goal of the tutorial is not to build a camera app, but rather to add speech recognition functionality on top of it, this tutorial will not discuss about how to use the Android Camera API. If you are interested in learning how to use the Android Camera API, please check
http://developer.android.com/guide/topics/media/camera.html.

Once you get the Camera source code, please open it up on Android Studio.

Verify that the camera is working:
you should be able to see the camera preview and take pictures. You will be able to find the pictures in the DCIM/DemoApp folder

<img src="http://i.imgur.com/xuTwgnw.png" alt="Camera Sample" width="700" />

##Install Library Dependencies

Before we continue, we need to install the Pocket Sphinx SDK to recognize the keyword.
Get the Pocket Sphinx library dependencies. Preferably get it from my repo [here](https://github.com/manask88/PocketSphinx).

Merge all the files from the PocketSphinx folder into the camera client project: all the contents in the app folder from the PocketSphinx folder should be placed in the app folder from the camera client project.
Add this code to your grade app file (the one in the app module)

```gradle

dependencies {
     //...
     compile files('libs/pocketsphinx-android-5prealpha-nolib.jar')
     //...
}

ant.importBuild 'assets.xml'
preBuild.dependsOn(list, checksum)
clean.dependsOn(clean_assets)

```

##Setup Microphone recording access:
Add the proper microphone recording permission to the AndroidManifest.xml within the manifest node:

```xml
    <uses-permission android:name="android.permission.RECORD_AUDIO" />


```
Once you add this, Pocket Sphinx will have access to the phone's microphone and will be able to record audio. Make sure that permissions are defined before the &lt;application&gt;...&lt;/application&gt; is declared.

##PocketSphinx Setup 
Let's create a class that will manage all the Speech Recognition tasks. We will begin by setting up and creating the PocketSphinx Speech Recognizer. Create a Java class called SpeechRecognizer Manage with the following code:
```java

public class SpeechRecognizerManager {


    /* Named searches allow to quickly reconfigure the decoder */
    private static final String KWS_SEARCH = "wakeup";
    /* Keyword we are looking for to activate menu */
    private static final String KEYPHRASE = "ok camera";
    private edu.cmu.pocketsphinx.SpeechRecognizer mPocketSphinxRecognizer;
    private static final String TAG = SpeechRecognizerManager.class.getSimpleName();
    private Context mContext;


    public SpeechRecognizerManager(Context context){
        this.mContext=context;

        initPockerSphinx();
    }
    private void initPockerSphinx(){

        new AsyncTask<Void, Void, Exception>() {
            @Override
            protected Exception doInBackground(Void... params) {
                try {
                    Assets assets = new Assets(mContext);

                    //Performs the synchronization of assets in the application and external storage
                    File assetDir = assets.syncAssets();


                    //Creates a new speech recognizer builder with default configuration
                    SpeechRecognizerSetup speechRecognizerSetup = SpeechRecognizerSetup.defaultSetup();

                    speechRecognizerSetup.setAcousticModel(new File(assetDir, "en-us-ptm"));
                    speechRecognizerSetup.setDictionary(new File(assetDir, "cmudict-en-us.dict"));

                    // To disable logging of raw audio comment out this call (takes a lot of space on the device)
                    //    speechRecognizerSetup.setRawLogDir(assetDir)

                    // Threshold to tune for keyphrase to balance between false alarms and misses
                    speechRecognizerSetup .setKeywordThreshold(1e-45f);

                    // Use context-independent phonetic search, context-dependent is too slow for mobile
                    speechRecognizerSetup.setBoolean("-allphone_ci", true);

                    //Creates a new SpeechRecognizer object based on previous set up.
                    mPocketSphinxRecognizer=speechRecognizerSetup.getRecognizer();

                    // Create keyword-activation search.
                    mPocketSphinxRecognizer.addKeyphraseSearch(KWS_SEARCH, KEYPHRASE);
                } catch (IOException e) {
                    return e;
                }
                return null;
            }

            @Override
            protected void onPostExecute(Exception result) {
                if (result != null) {
                    Toast.makeText(mContext, "Failed to init pocketSphinxRecognizer ", Toast.LENGTH_SHORT).show();
                } else {
                    switchSearch(KWS_SEARCH);  
                }
            }
        }.execute();

    }


    private void switchSearch(String searchName) {
        mPocketSphinxRecognizer.stop();

        if (searchName.equals(KWS_SEARCH))
            mPocketSphinxRecognizer.startListening(searchName);

    }

```


##Pocket Sphinx Listener

With the previous code, Pocket Sphinx will already work. However, we need to tap into its events so that we are able to act on them. Let's create PocketSphinxRecognitionListener in the same SpeechRecognizerManager java class:


```java
protected class PocketSphinxRecognitionListener implements edu.cmu.pocketsphinx.RecognitionListener {

        @Override
        public void onBeginningOfSpeech() {
        }


        /**
         * In partial result we get quick updates about current hypothesis. In
         * keyword spotting mode we can react here, in other modes we need to wait
         * for final result in onResult.
         */
        @Override
        public void onPartialResult(Hypothesis hypothesis) {
            if (hypothesis == null)
                return;


            String text = hypothesis.getHypstr();
            if (text.equals(KEYPHRASE)) {
                Toast.makeText(mContext,"You said:"+text,Toast.LENGTH_SHORT).show();

                switchSearch(KWS_SEARCH);
            }
        }

        @Override
        public void onResult(Hypothesis hypothesis) {
        }

        @Override
        public void onEndOfSpeech() {
        }

        public void onError(Exception error) {
        }

        @Override
        public void onTimeout() {
        }

    }


```

We created the PocketSphinxRecognitionListener class. We should also create an instance of it and add it to the pocketSphinxRecognizer object:

```java

 private void initPockerSphinx(){

        new AsyncTask<Void, Void, Exception>() {
            @Override
            protected Exception doInBackground(Void... params) {
                try {
                     //...
                    mPocketSphinxRecognizer.addListener(new PocketSphinxRecognitionListener());
                     //...


```

##Start the SpeechRecognizer Manager

Now that we have listeners for PocketSphinx, we should be able to test it out. Let's write the following code in the MainActivity class:

```java


public class MainActivity extends ActionBarActivity {
//...
    private SpeechRecognizerManager mSpeechRecognizerManager;

//...

 protected void onCreate(Bundle savedInstanceState) {

        //...
        mSpeechRecognizerManager=new SpeechRecognizerManager(this);
        //...




    }
}
```

Execute your app, say "ok camera". You should get a Toast message.



<img src="http://i.imgur.com/MIZ2qxX.png" alt="Camera Sample" width="700" />

##Google Speech API Setup
Now that Pocket Sphinx is up and running we need to integrate the Google Speech API as well. In the SpeechRecognizer java class write the following code:

```java

public class SpeechReconizerManager  {
//...
    protected android.speech.SpeechRecognizer mGoogleSpeechRecognizer;
    protected AudioManager mAudioManager;
    protected Intent mSpeechRecognizerIntent;
//...

   public SpeechReconizerManager(Context context){
        //... make sure you write this line after mContext was asigned
        initGoogleSpeechRecognizer();
        //...

    }

    private void initGoogleSpeechRecognizer(){
        mAudioManager = (AudioManager) mContext
                .getSystemService(Context.AUDIO_SERVICE);
        mGoogleSpeechRecognizer = android.speech.SpeechRecognizer
                .createSpeechRecognizer(mContext);

        mSpeechRecognizerIntent = new Intent(
                RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        mSpeechRecognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
                RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
        mSpeechRecognizerIntent.putExtra(
                RecognizerIntent.EXTRA_CALLING_PACKAGE,
                mContext.getPackageName());

    }
```

##Google Speech API Listener

Similarly to Pocket Sphinx, we will need a listener to be able to tap into the Google Speech API's events to act accordingly. Copy the following code in the SpeechRecpgnizerManager java class:

```java

protected class GoogleRecognitionListener implements
            android.speech.RecognitionListener {

        private final String TAG = GoogleRecognitionListener.class
                .getSimpleName();

        @Override
        public void onBeginningOfSpeech() {
        }

        @Override
        public void onEndOfSpeech() {
        }

        @Override
        public void onReadyForSpeech(Bundle params) {
        }

        @Override
        public void onRmsChanged(float rmsdB) {
        }

        @Override
        public void onBufferReceived(byte[] buffer) {

        }

        @Override
        public void onError(int error) {
            Log.e(TAG, "onError:" + error);

            if (error == android.speech.SpeechRecognizer.ERROR_SPEECH_TIMEOUT
                    || error == android.speech.SpeechRecognizer.ERROR_NO_MATCH) {

            mPocketSphinxRecognizer.startListening(KWS_SEARCH);

            }
        }

        @Override
        public void onPartialResults(Bundle partialResults) {

            if ((partialResults != null)
                    && partialResults
                    .containsKey(android.speech.SpeechRecognizer.RESULTS_RECOGNITION)) {
                ArrayList<String> heard = partialResults
                        .getStringArrayList(android.speech.SpeechRecognizer.RESULTS_RECOGNITION);
                float[] scores = partialResults
                        .getFloatArray(android.speech.SpeechRecognizer.CONFIDENCE_SCORES);
                // receiveWhatWasHeard(heard, scores);

                for (int i = 0; i < heard.size(); i++) {
                    Log.d(TAG, "onPartialResultsheard:" + heard.get(i)
                            + " confidence:" + scores[i]);

                }
            }

        }
        @Override
        public void onResults(Bundle partialResults) {
            if ((partialResults != null)
                    && partialResults
                    .containsKey(android.speech.SpeechRecognizer.RESULTS_RECOGNITION)) {
                ArrayList<String> heard = partialResults
                        .getStringArrayList(android.speech.SpeechRecognizer.RESULTS_RECOGNITION);
                float[] scores = partialResults
                        .getFloatArray(android.speech.SpeechRecognizer.CONFIDENCE_SCORES);

                for (int i = 0; i < heard.size(); i++) {
                    Log.d(TAG, "onResultsheard:" + heard.get(i)
                            + " confidence:" + scores[i]);

                }
                //do something here
            }
            mPocketSphinxRecognizer.startListening(KWS_SEARCH);


        }

        

        @Override
        public void onEvent(int eventType, Bundle params) {

        }

    }

```


##Integrate Pocket Sphinx and Google Speech API

Now, both Speech Recognition API have been set up and their listeners have been created as well. Pocket Sphinx starts listening for the user's speech as soon as the app is initialized. The Google Speech API needs to start listening as soon as the user says the keyword. Write the following code in the SpeechRecognizerManager:

```java

    protected class PocketSphinxRecognitionListener implements edu.cmu.pocketsphinx.RecognitionListener {


     public void onPartialResult(Hypothesis hypothesis) {
            if (hypothesis == null)
                return;


            String text = hypothesis.getHypstr();
            if (text.equals(KEYPHRASE)) {
                Toast.makeText(mContext,"You said:"+text,Toast.LENGTH_SHORT).show();
                mGoogleSpeechRecognizer.startListening(mSpeechRecognizerIntent);
                mPocketSphinxRecognizer.cancel();
            }
        }

}


```


Now, we can start the app, say "ok camera". Pocket Sphinx will trigger the Google API. After that, you can say "take picture". You should be able to see the logs in your console.


<img src="http://i.imgur.com/23R2MuC.png" alt="Logcat" width="1000" />

However, you will notice that this process only works once. We need to restart PocketSphinx after it was stopped when we started the Google API. Write the following code:


```java
 protected class GoogleRecognitionListener implements
            android.speech.RecognitionListener {

        @Override
        public void onResults(Bundle partialResults) {
 //...
            mPocketSphinxRecognizer.startListening(KWS_SEARCH);
 //...

        }


}
```

##Bringing it together

Currently, both recognizers are working. The keyword is recognized and after that, a voice command can be said. Now, we need the app to act upon those commands. Create a OnResultListener java interface in the SpeechRecognizerManager class:

```java
    public interface OnResultListener
    {
        public void OnResult(ArrayList<String> commands);
    }

```


Add the following code to the SpeechRecognizer Manager:
```java


public class SpeechReconizerManager {
//...
    private OnResultListener mOnResultListener;

//...

 protected class GoogleRecognitionListener implements
            android.speech.RecognitionListener {
     //...
     @Override
        public void onResults(Bundle partialResults) {
            if ((partialResults != null)
                    && partialResults
                    .containsKey(android.speech.SpeechRecognizer.RESULTS_RECOGNITION)) {
                ArrayList<String> heard = partialResults
                        .getStringArrayList(android.speech.SpeechRecognizer.RESULTS_RECOGNITION);
                float[] scores = partialResults
                        .getFloatArray(android.speech.SpeechRecognizer.CONFIDENCE_SCORES);

                for (int i = 0; i < heard.size(); i++) {
                    Log.d(TAG, "onResultsheard:" + heard.get(i)
                            + " confidence:" + scores[i]);

                }

                //sends list of words to mOnResultListener
                if (mOnResultListener!=null){
                mOnResultListener.OnResult(heard);
                }

            }

            mPocketSphinxRecognizer.startListening(KWS_SEARCH);


     }
     //...

 public void setOnResultListner(OnResultListener onResultListener){
        mOnResultListener=onResultListener;
    }


}
```


The Main Activity java class should implement the SpeechRecognizerManager.OnResultListener listener and write the following code in the same class as well:

```java

    @Override
    protected void onCreate(Bundle savedInstanceState) {
    //...this should be inserted after SpeechRecognizerManager class has been instantiated
    mSpeechRecognizerManager.setOnResultListner(this);
    //...


       @Override
    public void OnResult(ArrayList<String> commands) {

        for(String command:commands)
        {
            if (command.equals("take picture")){
                Toast.makeText(this,"You said: take picture", Toast.LENGTH_SHORT).show();
                mCamera.takePicture(null, null, mPictureCallback);
                return;
            }

        }
    }
}

```


Run the app again. If we say "ok camera" and then "take picture", the camera will take a picture!

<img src="http://i.imgur.com/HLaBJhV.png" alt="Final app" width="700" />

Congratulations!. You were able to create your first voice enabled app!. Now, add more cool features such as changing to the front camera, or closing the app using voice.

The full source code for this app can be downloaded [here](https://github.com/manask88/speechrecognitiondemoapp) for review as well.