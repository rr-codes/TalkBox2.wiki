The app is organized in various classes and structures, with the levels of organization described below.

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

## The Configurator

## The Simulator

## The Audio Wizard