## Introduction
The TalkBox software has multiple features that allows users to customize the program to their liking. The number of buttons displayed as well as the number of sets can be customized. With each button, you can customize them in 1 of 3 features listed:
* ### TTS
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;By providing a word or a phrase, the TalkBox generates a voice using google’s TTS API to say the word or phrase (1 of 6 voices can be &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chosen for each word or phrase). This feature supports both an online and offline version (maryTTS).
</p>

* ### Importing existing audio file
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;By providing an existing audio file, the TalkBox can integrate the audio file’s audio into one of its buttons.
</p>

* ### Recording 
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The TalkBox also allows users to record audio to be implemented into one of its buttons.
</p>

There also exists a feature that allows users to **build sentences dynamically** given the verb, subject and object. When these 3 are given, the user can choose to format the sentence in present, past, or future tense and play it. This feature does not implement the sentence into a button on the TalkBox. 
<p>
Each of the features that implemented audio into a TalkBox button were tested in their own class. The dynamic sentence building feature was tested in the TTS testing class.  
</p>
