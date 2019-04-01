TalkBox is an internet-connected TTS device for both pre-set phrsases and on-the-fly generated phrases. With TalkBox Configurator, you can configure your own TalkBox device, and see how it acts with the TalkBox Simulator.
This guide will walk you through how to use TalkBox Configurator & Simulator. Happy talking!

### Table of Contents
* [Getting Started](getting-started)
  * [Creating a New Project](creating-a-new-project)
  * [Opening an existing Project](opening-an-existing-project)
* [Using the Configurator](using-the-configurator)
  * [The Audio Wizard](the-audio-wizard)

# Getting Started
First, make sure you have the latest version of TalkBox, available [here](https://github.com/richardrobinson0924/TalkBox2/releases). Once you open the app, the Document Chooser window appears.

Here, you can:
* Open a recent configuration project from the sidebar
* Open a configuration project from your computer
* Create a new configuration project

![File Chooser](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/Screen%20Shot%202019-04-01%20at%205.40.19%20AM.png)

## Creating a new Project
To create a new TalkBox Project, just click `New TalkBox Directory`, which opens the Project Wizard. From here, you can customize the project's name, the number of audio buttons and sets for the TalkBox, and where to save the project. Once done, click `Finish` to create the project and open it.

## Opening an existing Project
If you have previous talkBox projects, or a connected TalkBox device, select `Open Existing Directory` and select the Project to open it in the Configurator

# Using the Configurator
Now that you have a project opened in the Configurator, it's time to learn how to use its feature-rich capabilities.

![Configurator](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/Untitled-2.png)

Each button consists of audio, a name, an image. If a button isn't empty, click the button to hear its audio. If you would like to remove or change it, simply right click the button. Each button also displays its frequency; that is, the percentage of times it has been pressed in either the Simulator or TalkBox device. This is helpful in determining the priority of the buttons.

There are three main ways of adding audio to buttons in the Configurator:
* Using `File > Import Audio Files`: From here, you can import an entire folder of audio to have each audio file fill up the buttons until there are no more files or buttons available. (_Note:_ You can select any folder, and the Configurator will only extract the `*.wav` audio files from the folder)
* Drag 'n Drop: You can also simply drag an applicable audio file from your computer to any button to set the button's audio 
* [Using the Audio Wizard](https://github.com/richardrobinson0924/TalkBox2/wiki/Configurator-User-Guide#the-audio-wizard)

## The Audio Wizard
The Audio Wizard is the most customizable way of configuring a button. To access the Wizard, click on an empty button, or right click an existing button and select `Change`. The Wizard then guides you through the various options:

1. **Choose how to add Audio**: You can either use TTS, select an existing `*.wav` file, or record your own audio. If in doubt, select TTS, which allows you to enter a phrase and select a voice. A powerful natural language generator then creates an audio file using that phrase.
2. **Select the Audio**: Depending on the option you choose, configure your preferred audio
3. **Choose a Name**: Enter a name to be associated with this button. Most commonly, an action associated with the phrase is used.
4. **Choose an Image**: Lastly, select an image to use for the button. If no image is selected, the default image will be used.

Once you are satisfied with your choices, click `Finish` to exit the Wizard and see your newly created button.

## Custom Phrase List
The Custom Phrase List allows you to set parts of speech words (such as objects, subjects, and verbs), for use with the on-the-fly phrase generator in the TalkBox Device.

To access the list, go to `Edit > Custom Phrase List`. In each tab, you can add, delete, or rearrange words. The list has the following tabs corresponding to parts of speech:
* **Verbs:** Verbs are simply actions, such as 'run', 'eat', and 'dance'. Don't worry about plurality or tense, TalkBox handles all of that automatically.
* **Subjects:** These reference living things and pronouns, such as 'I', 'you', 'she', 'Bob', and 'they'. Typically, the subject is the one doing the action of the verb.
* **Objects:** A noun associated with the verb, typically prefaced with `the`, such as 'the apple'.