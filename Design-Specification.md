The app is organized in various classes and structures, with the levels of organization described below.

### Table of Contents
* [Data Structure](https://github.com/richardrobinson0924/TalkBox2/wiki/Design-Specification#data-structure)
* [High Level Organization](high-level-organization)
* [Individual Components](individual-components)
  * [The File Chooser](the-file-chooser)
  * [The Configurator](the-configurator)
    * [Undo Functionality](undo-functionality)
  * [The Simulator](the-simulator)
  * [The Audio Wizard](the-audio-wizard)

# Data Structure
The necessary data of the application is serialized into a file as a `TalkBoxData` object, then placed in a directory with the relevant resources under the following hierarchy

```
Project
├─ Audio/
├─ Images/
└─ project.tbc
```

The data of each button is stored in a basic JavaBeans serializable `Entry` class, with fields for the button's image file, name, audio file, and frequency. All data is then stored in an ArrayList in `TalkBoxData`.

The `Entry` class applies the Builder design pattern in an inner class, so as to easily instantiate an Entry object with some or all of the fields.

# High Level Organization
The broadest organization of the system can be described by the interactions between the various critical stages, namely:
* The File Chooser stage
* The Configuration stage
* The Simulator Stage
* The Audio Wizard stage

A decision was made to refactor the program such that the Simulator was simply a stage created from the Configurator stage, resulting in a single Application class and a single `jar` file, instead of separate applications for both the Simulator and the Configurator. This refactoring was made so as to simplify the interaction for the user, as it is redundant to have two different applications for one program. As well, the Configurator and Simulator are likely to be used in conjunction.

The overarching class diagram of these classes is presented as follows:

<p align="center">
<img src="https://raw.githubusercontent.com/richardrobinson0924/TalkBox2/master/Images/Main222.png" width="400">
</p>

The lowest-based class is the `Main` class, as by definition it extends the `Application` class and initiates the application itself via the `start()` method, which then directly creates and displays `SplashStage`.

Once in the class, the user has various options, all of which ultimately lead to the `ConfigStage` class being called using the appropriate directory. The `ConfigStage` is the most prominent stage, and consequently has the most dependencies to other classes. 

The class itself populates the buttons using the deserialized `TalkBoxData` object, specifically its list of `Entry` objects. If the user intends to add data, the class creates and displays a new `AddWizardView` object, which creates or modifies an `Entry` object and adds it to the list.

The only event which triggers the stage to pass control is the `Open Simulator` action, which creates a `SimulatorStage` and waits for it to be dismissed. Such stage retrieves the necessary data from the serialized file as a `TalkBoxData` object using `Entry`s.

# Individual Components

## The File Chooser
As with most applications, TallBox presents a Document / File Chooser upon application launch:

![diag1](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/sbjnksb.png)

The main method immediately invokes `SplashStage`. From here, the user may
* Open a recent file
* Open a file from their computer
* Create a new Configuration project

For the former two options, the class creates and passes control to the `ConfigStage` class, which loads the project using its `TalkBoxData` object. For the latter option, a new `CreateConfigWizard` stage is created, which guides the user in creating a new project. Once completed, a new `TalkBoxData` object is created using the specified parameters, and `ConfigStage` is loaded similarly as the former options

## The Configurator
The `ConfigStage` is the most prominent stage, and is where the user previews and customizes their project. From this stage, they can induce multiple actions, such as:
* Previewing audio
* Adding Audio
* Removing / Changing Buttons
* Launching the `Custom Phrase List` stage
* Undoing previous actions
* Importing audio via FileChooser or Drag 'n Drop
* Launching the simulator

![config](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/config.png)

The layout of the stage consists of a paginated FlowPane of `AudioButton`s, which is a class extending `Button` to provide easy access and customization for the button's properties and `TalkBoxData`, and maintaining a consistent style. Each `AudioButton` instance has a context menu, graphic, text, and drag and drop capabilities. 

When a button is pressed, if the button is empty the audio is then played. Otherwise, the `AddWizardView` stage is invoked, which consists of multiple panes which extend `WizardPane` to guide the user through the creation of a button. The `AddWizardView` class provides references to each `WizardPane`, which it then uses to generate and display the wizard when called, as detailed [here](the-audio-wizard).

Additionally, the user can launch the `SimulatorStage` and `CustomDataView` stages for their applicable usage. When `SimulatorStage` is called, the serialized file is saved and then retrieved by the stage.

### Undo Functionality
The Configurator also features standard Undo functionality, implemented using the Command Design Pattern. More specifically, there exists a singleton `History` class with an inner `Command` interface and a `Stack<Command>` field. The `Command` interface defines `execute()` and `undo()` methods.

There are three commands which implement the undo functionality:
* `ChangeCommand`: This command is to be used when adding or changing an `Entry` in the TalkBox. If acting to replace an existing button, it creates an internal `RemoveCommand` to handle the removal, and then adds the new `Entry`

*  `RemoveCommand`: This command removes all data from the `Entry`, and moves the corresponding audio and image files to a temporary directory. When undone, the files are moved back. Upon exiting the application, the temporary files are discarded.

* `ImportCommand`: This command repeatedly calls `ChangeCommand` for each entry until either (a) there are no files left or (b) there are no empty `Entry`s remaining

A command is called via:
```java
History.getInstance().execute(new FooCommand()));
```
and the most recent command is undone via:
```java
History.getInstance().undo();
```

<p align="center">
<img src="https://raw.githubusercontent.com/richardrobinson0924/TalkBox2/master/Images/undo.png" width="500">
</p>

## The Simulator
The `SimulatorStage` is launched via `View > Open Simulator` from the `ConfigStage`. The stage has two main modes – default and custom – which are both associated with their respective custom `Button` class implementations. The two modes are toggled via the `Custom` toggle button.
* **Default**: This mode uses a FlowPane of `SimButton`s, in which each button displays their respective names and graphics. When pressed, the audio plays and the frequency field of the button's `Entry` is incremented.
* **Custom** This mode uses a FlowPane of `CustomPhraseButton`s. Each page in the pagination is associated with a part of speech as designated in the `ConfigStage`'s `Custom Phrase List`. Each button per page then corresponds to a data element in the list. The user selects a variety of these words, and a custom phrase is generated in real-time and displayed on the Simulator.

![sim](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/sim.png)

## The Audio Wizard
The audio wizard is invoked when either a button whose `Entry == null` is clicked, or when a button is right clicked > `Change` is selected. Each pane extends the `WizardPane` class to be incorporated into the Wizard. As well, each pane overrides the `WizardPane` `onEnteringPage()` method to set the corresponding next pane. In the wizard, the user goes through the following sequence:
* The `IntroPane` is initially showed. Here, the user selects the method by which they wish to add audio.
  * `TTS`: If this option is selected, the Wizard advances to the `TTSPane`, in which the user enters a phrase and selects a voice. (If disconnected from internet, the default low quality voice is used and the option is disabled)
  * `WAV File`: In the `WavFilePane`, the user can select a pre-existing compatible `*.wav` file to use
  * `Record Audio`: In this pane, the user can directly record an audio clip by clicking the `Record` button, and clicking again stops the recording. The `Play` button plays back the recorded audio.
* Once one of the previous three panes are completed, the `NamePane` is invoked. Here, the user selects a name to assign to the button.
* Lastly, the user selects an image from the `ImagePane` by clicking on the button and choosing an applicable image from the system. If no image is selected, the default one is used.

Once the user completes the Wizard, a new `Entry` is created and assigned to its corresponding button. 

![wiz](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/configgggg.png)

# Sequence Diagram
The most common user action would be configuring an audio button using the `AddAudioView`. In doing so, the following sequence of method calls occur: 

![seq](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/njjkgg66g.png)

As shown, the view creates instances of the various panes and executes them sequentially. Only one of `RecordingPane`, `TTSPane`, and 'RecordPane` instances are shown to the user, depending on the selection made in `IntroPane`. After the selected pane, the name of the audio is set and the image is chosen. The stage returns to ConfigStage.