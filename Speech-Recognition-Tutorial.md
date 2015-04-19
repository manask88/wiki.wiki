This tutorial will guide you through the process to create a basic app where speech can be used to trigger events.

## App

Let's build an Android app step bu step. The app


The app will do the following:


To do this, we can organize the different components into the following objects:


1. Pocket Sphinx Client - Its a continuosly listeinging APi, it will trigger the Goolg Speech PI
2. Google Speech Api - Triggerd by Pocker sphinx, since this is way more accurate we will be using it to recognize the commands itself

The full source code for this app can be [downloaded here](https://github.com/codepath/android-rottentomatoes-demo) for review as well.



##PocketSphinx Setup 
Lets create a class that will manage all the Speech Recognition tasks. We will begin by setting up and created the PocketSphinx Speech Recognizer. Create a Java class called SpeechRecognizer Manage with the following code:
```java

public class SpeechReconizerManager  {

    /* Named searches allow to quickly reconfigure the decoder */
    private static final String KWS_SEARCH = "wakeup";
    /* Keyword we are looking for to activate menu */
    private static final String KEYPHRASE = "ok camera";
    private SpeechRecognizer pocketSphinxRecognizer;
    private static final String TAG = SpeechReconizerManager.class.getSimpleName();
    protected AudioManager mAudioManager;
    protected Intent mSpeechRecognizerIntent;
    protected android.speech.SpeechRecognizer googleSpeechRecognizer;
    private Context context;


    public SpeechReconizerManager(Context context){
        this.context=context;

        initPockerSphinx();
}
        private void initPockerSphinx(){

        new AsyncTask<Void, Void, Exception>() {
            @Override
            protected Exception doInBackground(Void... params) {
                try {
                    Assets assets = new Assets(context);

                    //Performs the synchronization of assets in the application and external storage
                    File assetDir = assets.syncAssets();


                    //Creates a new speech recognizer builder with default configuration
                    SpeechRecognizerSetup speechRecognizerSetup = defaultSetup();

                    speechRecognizerSetup.setAcousticModel(new File(assetDir, "en-us-ptm"));
                    speechRecognizerSetup.setDictionary(new File(assetDir, "cmudict-en-us.dict"));

                                    // To disable logging of raw audio comment out this call (takes a lot of space on the device)
                //    speechRecognizerSetup.setRawLogDir(assetDir)

                    // Threshold to tune for keyphrase to balance between false alarms and misses
                    speechRecognizerSetup .setKeywordThreshold(1e-45f);

                                    // Use context-independent phonetic search, context-dependent is too slow for mobile
                    speechRecognizerSetup.setBoolean("-allphone_ci", true);

                    //Creates a new SpeechRecognizer object based on previous set up.
                    pocketSphinxRecognizer=speechRecognizerSetup.getRecognizer();

                    // Create keyword-activation search.
                    pocketSphinxRecognizer.addKeyphraseSearch(KWS_SEARCH, KEYPHRASE);
                } catch (IOException e) {
                    return e;
                }
                return null;
            }

            @Override
            protected void onPostExecute(Exception result) {
                if (result != null) {
                    Toast.makeText(context,"Failed to init pocketSphinxRecognizer ",Toast.LENGTH_SHORT).show();
                } else {
                    switchSearch(KWS_SEARCH);
                }
            }
        }.execute();

    }




}

```


##Pocket Sphinx Listener

With the previous code, Pocket Sphinx will already work. However, we need to tap into its events so that we are able to act on them. Let's create PocketSphinxRecognitionListener in the same SpeechRecognizer java class:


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
                Toast.makeText(context,"You said:"+text,Toast.LENGTH_SHORT).show();

                switchSearch(KWS_SEARCH)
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


##Start the SpeechRecognizer Manager

Now that we have listeners for PocketSphinx, we should be able to test it out. Let's write the following code in the MainActivity class

```java


public class MainActivity extends ActionBarActivity {
//...
    private SpeechReconizerManager speechReconizerManager;

//...

 protected void onCreate(Bundle savedInstanceState) {

        //...
        speechReconizerManager=new SpeechReconizerManager(this);
        //...




    }
}
```