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
- the function is a member of `GrrnlrrAudioProcessorEditor`<sup>[1](#::)</sup> our AudioProcessorEditor class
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

Next we'll define a pointer to an `AudioSampleBuffer` which has the length and channel configuration of the file we are trying to load:s
```C++
ScopedPointer<AudioSampleBuffer> newBuffer = new AudioSampleBuffer(reader->numChannels, reader->lengthInSamples);
```

The -> is a useful [access specifier](http://en.cppreference.com/w/cpp/language/operator_member_access) that allows us to access the object reader is pointing to in a clean way <sup>[2](#arrow)</sup>.

Finally we read all the samples in the audio file into the `AudioSampleBuffer`:
```C++
reader->read(&newBuffer, 0, reader->lengthInSamples, 0, true, true)
```
The `read` function takes a number of arguments:
```C++
AudioSampleBuffer* buffer,
int startSample,
int numSamples,
int64 readerStartSample,
bool useReaderLeftChan,
bool useReaderRightChan
```

Lastly for debugging purposes we put a `cout` statement after the buffer is read that outputs some values as text to our console:
```C++
std::cout << "samples in buffer: " << newBuffer->getNumSamples() << std::endl;
```
This way we can check if everything is working at this point.

Because we don't really want to worry about the GUI or different threads at this point we define the path variable and execute the `loadAudioFile` function from the constructor of the AudioProcessorEditor class:
```C++
String path = "/Users/raffaelseyfried/dev/eigene/GRRNLRR/Resources/Piano_D11_High.wav";
loadSample(path);
```

The program should compile at this point and print the number of samples in your buffer <sup>[3](#sample)</sup>.

___
<a name="::">1</a>: As specified by the `::` 'scope qualifier'. Which means: `loadAudioFile` is in the scope of class `GrrnlrrAudioProcessorEditor`

<a name="arrow">2</a>: In this situation we want to access a member of the object reader is pointing to. For that to work correctly we first have to dereference the object reader is pointing to and then access this object. Verbosely we might write `(*reader).numChannels`. `->` is just a shorthand for that.

<a name="buffer">3</a>: Of course you'll need to substitute the path in my example for a suitable path to a audio file on your system.

## Playing the buffer
Let's take a closer look at the `processBlock` function now. As discussed to in the previous chapter the  `processBlock` function takes a reference to an `AudioSampleBuffer` as an argument. This buffer represents the current audio block and after execution of the function is passed to the soundcard. Our goal now is to fill the buffer that is passed in every block with the right samples from our soundfile.
