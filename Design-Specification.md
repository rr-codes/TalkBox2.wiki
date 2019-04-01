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

The overarching class diagram of these classes is presented as follows:

![class](https://github.com/richardrobinson0924/TalkBox2/blob/master/Images/Main222.png)


# Individual Components

## The File Chooser

## The Configurator

## The Simulator

## The Audio Wizard