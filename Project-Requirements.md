# Introduction

## Purpose

This requirements document describes what the TalkBox can do for a user. It gives an outline of the functionalities the TalkBox has and a brief description of acceptance/use cases.

## Scope

The TalkBox is a device that helps the speech-impaired communicate. The user can set the amount of buttons based on their number of audio files and then bind any sound file to the buttons in the TalkBox. They can then push the buttons via the user interface to convey their message. 

Methods of input:
* Text to speech: Takes the inputs of users and reads them as audio. The user can then bind this audio file to a button.
* Bind pre-recorded audio file to buttons
* Record audio and bind it to buttons.
* Use custom functionality to construct sentences using previously entered words. Then play this sentence as an audio file.

## Users

As mentioned previously the target audience of this app are the speech-impaired. That being said it can also be used by their friends, family or caretakers who want to help the user communicate by recording audio. The talkbox can also be used by users whose primary language of communication is not english. These users can input the texts and play them back with perfect english in order to communicate. 

# Functional Requirements

The Requirements listed below describe in detail “What” the Talkbox can do for the user.

* The User can create a new TalkBox file
* The User can open a old TalkBox file
* The User can open a recent talkbox file from sidebar
* The User can name their TalkBox file
* The User can use their previous settings for a new TalkBox
* The User can set the number of audio buttons
* The User can set the number of audio sets
* The User can set the directory for their file
* The User can resize the talkbox app
* The User can import audio files to a button
* The User can set an audio file using text to speech
* The user can set the audio file by recording audio
* The user can play the audio files by pressing the appropriate buttons
* The user can play their files before committing it to a button
* The user can set an image to a button
* The user can type words into the custom phrase list
* The user can open the simulator
* The user can select words from the phrase list to construct a sentence
* The user can select the tense of the sentence
* The logger records the actions of the user


# Use Cases

### Case 1
**Description**: User wants to start using the talkbox app

**Main Events**:
* User chooses new configuration
* User names the application
* User sets number of audio button
* User sets number of audio sets

**Side Events**:
* User chooses open configuration
* User uses button to play sounds

### Case 2
**Description**: User wants to import file to the system

**Main Events**:
* User selects file
* User selects import audio file
* User selects file they want to import
* User plays files using buttons


### Case 3
**Description**: User wants set buttons using text to speech

**Main Events**:
* User selects the button
* User selects TTs and clicks next
* User types phrase
* User selects voice and clicks next
* User types name of the button
* User clicks finish (using default image)
* User presses button to play sound


**Side Events**:
* Same steps are repeated whenever user wants to use text to speech

### Case 4
**Description**: User wants set buttons to audio file

**Main Events**:
* User selects the button
* User selects Wav file and clicks next
* User selects audio file
* User selects next
* User types name of the button
* User clicks finish (using default image)
* User presses button to play sound

**Side Events**:
* Same steps are repeated whenever user wants to select audio file

### Case 5
**Description**: User wants to set button to recorded audio

**Main Events**:
* User selects the button
* User selects Record audio and clicks next
* User selects record
* User records sound
* User selects stop
* User selects play
* User selects next
* User types name of the button
* User clicks finish (using default image)
* User presses button to play sound


**Side Events**:
* Same steps are repeated whenever user wants to record audio

### Case 6
**Description**: User wants to set custom words

**Main Events**:
* User selects edit
* User custom phrase list
* User types verbs
* User types subjects
* User types object
* User closes custom phrase list
* User selects view
* User selects open in simulator
* User selects custom
* User selects verb, selects next
* User selects subject, selects next
* User selects object, selects next
* User selects tense
* User selects play

# Acceptable Test Cases
JUnit tests were conducted for each of the functional requirements, all of which passed.

# Conclusion
The TalkBox application is complete and is able to be used in all use cases, furthermore it satisfies all the functional requirements outlined as proven by it passing acceptances cases for said requirements.