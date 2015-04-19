This tutorial will guide you through the process to create a basic app where speech can be used to trigger events.

## App

Let's build an Android app step bu step. The app


The app will do the following:


To do this, we can organize the different components into the following objects:


1. Pocket Sphinx Client - Its a continuosly listeinging APi, it will trigger the Goolg Speech PI
2. Google Speech Api - Triggerd by Pocker sphinx, since this is way more accurate we will be using it to recognize the commands itself

The full source code for this app can be [downloaded here](https://github.com/codepath/android-rottentomatoes-demo) for review as well.

Lets create a class that will manage all the Speech Recognition tasks. Create a Java class called SpeechRecognizer Manage with the following code:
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
                    pocketSphinxRecognizer.addListener(new PocketSphinxRecognitionListener());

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
