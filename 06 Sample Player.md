# Sample Player
## Warning
During the development process it is very likely that you will make mistakes which can lead to very high levels of unwanted noise and direct current! Be sure to protect your ears and your hardware by choosing a very low listening level and don't use too expensive equipment (High levels of DC can damage your loudspeakers and amplifiers)! I personally often used headphones but didn't put them on to check if there was any unexpected behavior before I switched on my studio monitors. Also I often used my laptops internal speakers in the early stages of development when I wasn't sure what exactly was going on.

## Before we start
To check if JUCE is setup correctly we should first compile the project and then open it in the [JUCE Plugin-Host](https://www.juce.com/doc/tutorial_create_projucer_basic_plugin). This should look something like this:
![Intial State](http://raffaelseyfried.de/GRNLR/SamplePlayer/Initial_State.png)

## Setup
First we declare a variable `formatManager` of the type `AudioFormatManager` in the file `PluginEditor.h`:

```C++
AudioFormatManager formatManager;
```

The [`AudioFormatManager`](https://www.juce.com/doc/classAudioFormatManager) class keeps a list of audio formats (such as WAVE or AIFF) and can decide which to use when opening a file. We use it here to be able to load audio files of different types.

In the `AudioProcessor.h` file we declare two variables:
```C++
AudioSampleBuffer buffer;
int filePosition;
```
The `AudioSampleBuffer` class will hold the audio data we'll load later. The data is essentially a list of sample values for each channel. With the integer `filePosition` we will keep track of which sample we should be reading right now.

Finally we will initialize the variable `formatManager` in the constructor of the AudioProcessorEditor class (refer back to the last chapter where to find that).

```C++
formatManager.registerBasicFormats();
```

## Loading the file
Now we declare the function we will be loading the File with. In addition to loading the file into a `AudioSampleBuffer` the resulting buffer should also be made available to the `AudioProcessor` object. The function is a member of `AudioProcessorEditor` so we'll put the declaration in the header file for the class. The function will also have a `String` argument to pass the path of the audio file into:

```C++
void loadAudioFile(String);
```

We'll put the definition of the function in the `.cpp` file for the `AudioProcessorEditor` Class:

```C++
void GrrnlrrAudioProcessorEditor::loadAudioFile(String path)
{

}
```

Here we can see some properties of the function:
- the function is `void` it produces no return values
- the function is a member of `GrrnlrrAudioProcessorEditor` (specified by the `::` 'scope qualifier'. Which means: `loadAudioFile` is in the scope of class `GrrnlrrAudioProcessorEditor`) our AudioProcessorEditor class
- the function takes an argument `path` of type `String`

In the function body we declare a variable which will hold information about the audio file we are trying to load:

```C++
const File file (path);
```

We don't want the variable to change after we define it so we make the variable [`const`](http://www.learncpp.com/cpp-tutorial/2-9-symbolic-constants-and-the-const-keyword/) which disallows just that. For loading the contents of a file into a buffer we need to find out some of it's properties most notably it's length and number of channels. Most of these properties can be accessed with the `AudioFormatManager` class we introduced earlier. We use the `AudioFormatManager` too create a pointer to an object of another class the `AudioFormatReader`. The `AudioFormatReader` is used to read the contents of a specific audio format the information of which is provided by the `AudioFormatManager`:

```C++
ScopedPointer<AudioFormatReader> reader(formatManager.createReaderFor(file));
```
The [`ScopedPointer`](https://www.juce.com/doc/classScopedPointer) class implements a pointer that is automatically deleted when the program leaves [scope](http://en.cppreference.com/w/cpp/language/scope). When using a `ScopedPointer` we don't have to worry about the pointer being accessed in some illegal way (for example when the object it points to is already deleted). We need to access the `AudioFormatReader` with a pointer because it is an '[abstract class](https://en.wikibooks.org/wiki/C%2B%2B_Programming/Classes/Abstract_Classes)'.

Next we'll define a pointer to an `AudioSampleBuffer` which has the length and channel configuration of the file we are trying to load:

```C++
ScopedPointer<AudioSampleBuffer> newBuffer = new AudioSampleBuffer(reader->numChannels, reader->lengthInSamples);
```
