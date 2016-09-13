# Setting Up
## Project Structure
After creating and setting up the project with the projucer application there are four files in the
source folder:
* `PluginProcessor.h`
* `PluginProcessor.cpp`
* `PluginEditor.h`
* `PluginEditor.cpp`

Due to C++ conventions the definition and declaration of functions and classes are often split into different files. This is done to make the code more readable and more modular. The declarations are put into a header file (`.h`). The content of this file are "included" into another file via a `#include  "file.h"`  statement. The `#include` statement is substituted for code in the specified file by the compiler.

### Classes
The header files declare two [classes](http://www.cplusplus.com/doc/tutorial/classes/):
* `GrnlrAudioProcessor`
* `GrnlrAudioProcessorEditor`

The projucer creates the files as such that the classes are named `*NameOfProject*AudioProcessor` and `*NameOfProject*AudioProcessorEditor` respectively.

These two classes implement all the main functionality of the plugin: the `GrnlrAudioProcessor` class handles all processing of audio or midi and the `GrnlrAudioProcessorEditor` class everything concerning GUI and user interaction.

So why are the classes split up that way? GUIs often have to wait for either the user to input something or for callbacks from the operating system. The audio processing has to happen in real time so it is never a good idea to do anything asynchronous (like GUI or loading files) on the audio thread which the code in the AudioProcessor class is running on.

### PluginProcessor.h
This file declares the class `GrnlrAudioProcessor`. The class contains a number of attributes (member variables) and methods (member functions) not all of which are of importance to us right now. `GrnlrAudioProcessor` is a subclass of `AudioProcessor` that basically means that this class implements all of the features of it's superclass and add or changes some.
This behavior is called [inheritance](http://www.cplusplus.com/doc/tutorial/inheritance/) and we will come across this some more later on.

C++ classes have so called access specifiers for their members. The access specifiers are:
* protected (we're not really interested in this for now)
* private
* public

These keywords govern how we can interact with the class from the outside. Public members can be accessed from anywhere in the program whereas private members can only be accessed from inside the class.

The first two functions in our class are the *constructor* and the *deconstructor*:
```C++
GrnlrAudioProcessor();
~GrnlrAudioProcessor();

```
These are special functions responsible for initializing the class as well as allocating and deallocation space for the class in memory.

The next two functions
```C++
void prepareToPlay (double sampleRate, int samplesPerBlock) override;
void releaseResources() override;
```
are executed whenever there is a change the audio configuration (for example on the start of the program or when switching audio devices) or when audio shuts down. They handle setting correct values for the samplingrate or the blocksize or releasing resources like loaded samples when the programm shuts down.

Something you might have noticed is the keyword `override` at the end of the function declaration. This tells us that the function is overriding a virtual function declared a class this class inherits from. For me this the source for a lot of frustrating compiler errors and failing builds because most classes you can inherit from in JUCE have some virtual functions that you have to implement.

The next function we are interested in is:
```C++
void processBlock (AudioSampleBuffer&, MidiBuffer&) override;
```  

### PluginEditor.h
