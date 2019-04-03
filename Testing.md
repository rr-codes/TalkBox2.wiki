The TalkBox software has multiple features that were tested vigourously.

### Table of Contents
* [Introduction](#Introduction)
* [Test Plan](#Test-Plan)
    * [Dependencies](#Dependencies)
    * [Helper Methods](#Helper-Methods)
    * [Scope](#Scope)
    * [Naming](#Naming)
    * [Non-Tested features](#Non-Tested-features)
* [Test Implementation](#Test-Implementation)
    * [Testing TTS](#Testing-TTS)
    * [Testing Recording](#Testing-Recording)
    * [Testing Custom](#Testing-Custom)
* [Controlled Parameters](#Controlled-Parameters)
* [Coverage](#Coverage)

# Introduction
The TalkBox has many customizable features. The number of buttons displayed as well as the number of sets can be customized. With each button, you can customize them in 1 of 3 features listed:
1. ### TTS
<p>
By providing a word or a phrase, the TalkBox generates a voice using google’s TTS API to say the word or phrase (1 of 6 voices can be chosen for each word or phrase). This feature supports both an online and offline version (maryTTS).
</p>

2. ### Importing Existing Audio file
<p>
By providing an existing audio file, the TalkBox can integrate the audio file’s audio into one of its buttons.
</p>

3. ### Recording 
<p>
The TalkBox also allows users to record audio to be implemented into one of its buttons.
</p>

<br/>

There also exists a feature that allows users to **build sentences dynamically** given the verb, subject and object. This is the "Custom" feature on the TalkBox. When these 3 are given, the user can choose to format the sentence in present, past, or future tense and play it. This feature does not implement the sentence into a button on the TalkBox. 

<p>
Each of the features were tested in their own class (Except for the Import Existing Audio File).
</p>
<br/>
<br/>

# Test Plan 
<p>
The software was extensively tested to try to exhaust as many possible situations as possible with the current features of the software. 
</p>
<p>
The test cases that were implemented tested many of the functionality that exists when launching the talkbox on its first time. This includes going through the talkbox creation file, adding an audio with the TTS system, playing the audio file, and checking for existing nodes.
</p>
<p>
An example test would move the cursor or the app’s focus to the specific testing node and its functionality would be tested. For example, a test to check the functionality of a button would move the cursor on the button and click it. There are also many other tests that would check for the instance of objects in the app. For example, when the app is first launched, there wouldn’t exist any recent talkbox file. Thus, a test for this would check if the ListView for the recent talkbox files is empty.
</p>

The order of the methods were defined in **lexicographical order** by adding the following before the test class:

`“@FixMethodOrder(MethodSorters.NAME_ASCENDING)”` 

### Dependencies 
<p>
The following libraries were used for testing:
</p>

`org.hamcrest.hamcrest-all:1.3` <br/>
`org.hamcrest.hamcrest-all:1.3` <br/>
`org.junit.jupiter:junit-jupiter-api:5.5.0-M1` <br/>
`org.junit.platform:junit-platform-commons:1.5.0-M1` <br/>
`org.testfx:testfx-core:4.0.15-alpha` <br/>
`org.testfx:testfx-junit:4.0.15-alpha`

### Helper Methods 
<p>
Helper methods were also used such as:
</p>

`private <T extends Node> T lookfor(final String node) ` and <br/>
`writeText(String text)`

<p>
The first method above searched for the node, by its String ID, from the “TestingNodes” class. If the node is not found at the specific instance of the app, an error is thrown. The second method automated the keyboard being pressed given the string of characters. 
</p>

### Scope
The test cases revolved around testing the specific nodes at certain instances of the app. This means that if a node is not currently displayed on the app, it cannot be tested. These nodes are found in multiple java classes (`SplashStage`, `CreateConfigWizard`, etc.) and a corresponding “`TestingNodes`” class was made for each one. 

### Naming
<p> The naming convention for each test is in the following format:</p>

`testA_IAT1`


The `testA` shows that it is testing the first functionality of the app in its current state (testB tests the second functionality). The letters after the underscore (“_”) represents an acronym for the specific functionality being tested. In this case, `IAT1` is an acronym for “Initial Appearance Test 1”. The number represents the number of tests on the specific functionality and the first three letter describes the functionality. In case of confusion, the full name is also commented in the source code.

### Non-Tested features 
The Import Existing Audio file feature was not tested due to lack of planning and time.

<p>
</p>
<br/>

# Test Implementation
<p>
As stated, TTS, recording and importing audio features were tested. However, as each of these classes went through the same file creation process, tests A through G were the same. The following displays tests A through G:
</p>

| Test        | Acryonym                   | Functionality Tested  |
|:------------|:---------------------------|:----------------------|
| testA_IAT   | Initial Appearance Test    | Empty/Non-Empty "Recent" ListView, Appearance of Buttons.  |
| testB_SNF   | Set Name Foobar    | Sets the name of the Test File.  |
| testB_SON   | Set "Enablers" On    | Enables an extra swap button on the simulator ("Previous" button).  |
| testC_IDB   | Increment/Decrement Buttons    | Tests the increment and decrement functions to increase/decrease number of buttons.  |
| testD_IDS   | Increment/Decrement Sets   | Tests the increment and decrement functions to increase/decrease number of sets.  |
| testE_GBF   | Go Back/Forward            | The "Previous" and "Next" buttons on the wizard.  |
| testF_CSD   | Checking Storing Directory | Check functionality of browsing button  |
| testG_CFE   | Check File Exists          | Checks if the File exists  |

<p>
</p>
<br/>

### Testing TTS
<p>
Testing the TTS meant checking the audio for the different voices available provided by google's TTS API. The following table shows the test cases implemented for the TTS feature.
</p>

| Test        | Acryonym                   | Functionality Tested  |
|:------------|:---------------------------|:----------------------|
| testH_TTS   | Text-To-Speech             | Checks if the buttons layout exists and enters the TTS wizard.  |
| testI_TTS   | Text-To-Speech             | Enters text and plays the audio.  |
| testJ_TTS   | Text-To-Speech             | Tests the "Previous" and "Next" buttons on the wizard.  |
| testK_PAB   | Play Audio Button          | Plays the audio button on the Configurator app.  |
| testL_STTS  | Save TTS                   | Saves the audio button.  |
|... | More Text-To-Speech...             | Tests the different voices available. (Male 1-3) (Female 1-3)  |

<p>
</p>
<br/>

### Testing Recording
<p>
Testing the Recording requires the tester to have a read-to-use microphone that will record audio for 5 seconds. The following table shows the test cases implemented for the recording feature.
</p>

| Test        | Acryonym                   | Functionality Tested  |
|:------------|:---------------------------|:----------------------|
| testH_RAB   | Recording Audio Button     | Sets the button with audio recorded from the user's microphone.  |
| testI_CRB   | Click Recording Button     | Plays the audio button on the Configurator app.  |
| testJ_SAR   | Save Audio Recording       | Saves the audio button.  |

<p>
</p>
<br/>

### Testing Custom
<p>
Testing the Custom feature required enlisting verbs, subjects and objects into the list and choosing each word to make a sentence. This feature is available through the simulator, but the addition of words is made in the configurator "Custom Phrase List" under the "View" menu. The following table shows the test cases implemented for the custom feature.
</p>

| Test        | Acryonym                   | Functionality Tested  |
|:------------|:---------------------------|:----------------------|
| testH_SCF   | Set Custom Function        | Sets the "Custom Phrase List" with verbs, subjects and objects.  |
| testI_OST   | Open Simulator Test        | Opens the simulator and checks for elements.  |
| testJ_CSP   | Create Sentence and Play   | Creates the sentence in the simulator and plays it.  |
| testK_STTS  | Save TTS                   | Saves the Configurator.  |

_**Note that the Custom testing is not tested in its own class. It is tested in the TestTTSGui class.**_

<p>
</p>
<br/>

# Controlled Parameters
<p>
Due to a limited amount of resources, the TalkBox software could only be tested on a couple of hardware. Some of which included a MacBook Pro on MacOS 10.14.3, various Windows 8 and 10 machines. All devices performed equally and as expected.
</p>
<p>
Furthermore, the internet connection was either disabled or cut off during usage of the app. As some features of the app (specifically, the TTS Wizard) require a valid internet connection, the app will switch to an offline version if internet connection is not present. The offline version contains the maryTTS that will operate in the absence of Google's TTS API.
</p>
All devices tested had a sufficient Java version installed. Beta software was not tested.

<p>
</p>
<br/>

# Coverage
<p>
For each varying parameter of the operating system configuration, code coverage was enacted on the TalkBox Software. All coverage of each case exceeded over 70%, with much of the remaining parts being either (1) error-checking and messages and (2) prompting save messages upon exiting. 
</p>