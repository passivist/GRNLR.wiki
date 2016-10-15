# Sample Player
## Warning
During the development process it is very likely that you will make mistakes which can lead to very high levels of unwanted noise and direct current! Be sure to protect your ears and your hardware by choosing a very low listening level and don't use too expensive equipment (high levels of DC can damage your loudspeakers and amplifiers)! I personally often used headphones but didn't put them on to check if there was any unexpected behavior before I switched on my studio monitors. Also I often used my laptops internal speakers in the early stages of development when I wasn't sure what exactly was going on.

## Before we start
To check if JUCE is setup correctly we should first compile the project and then open it in the [JUCE Plugin-Host](https://www.juce.com/doc/tutorial_create_projucer_basic_plugin). This should look something like this:
![Intial State](http://raffaelseyfried.de/GRNLR/SamplePlayer/Initial_State.png)

## Setup
First we declare a variable `formatManager` of the type `AudioFormatManager` in the file `PluginEditor.h`:

```C++
AudioFormatManager formatManager;
```

The [`AudioFormatManager`](https://www.juce.com/doc/classAudioFormatManager) class keeps a list of audio formats (such as WAVE or AIFF) and can decide which to use when opening a file. We use it here to be able to load sound files of different types.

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
Now we declare the function we will be loading the File with. In addition to loading the file into a `AudioSampleBuffer` the resulting buffer should also be made available to the `AudioProcessor` object. The function is a member of `AudioProcessorEditor` so we'll put the declaration in the header file for the class. The function will also have a `String` argument to pass the path of the sound file into:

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

Finally we read all the samples in the sound file into the `AudioSampleBuffer`:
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

<a name="buffer">3</a>: Of course you'll need to substitute the path in my example for a suitable path to a sound file on your system.

## Playing the buffer
Let's take a closer look at the `processBlock` function now. As discussed to in the previous chapter the  `processBlock` function takes a reference to an `AudioSampleBuffer` as an argument. This buffer represents the current audio block and after execution of the function is passed to the soundcard. Our goal now is to fill the buffer that is passed in every block with the right samples from our sound file.

```C++
const int numSamplesInBlock = buffer.getNumSamples(); // [1]
const int numSamplesInFile  = fileBuffer.getNumSamples();

for (int i = getTotalNumInputChannels(); i < getTotalNumOutputChannels(); ++i) // [2]
    buffer.clear (i, 0, buffer.getNumSamples());

// return from the function if there's nothing in our buffer
if(fileBuffer.getNumSamples() == 0) return; // [3]

// [4.1]
for(int sample=0; sample<numSamplesInBlock; ++sample){
    for(int channel=0; channel<buffer.getNumChannels(); ++channel){
      // [4.2]
        float* channelData = buffer.getWritePointer(channel);
        const float* fileData = fileBuffer.getReadPointer(channel%fileBuffer.getNumChannels());
        // [4.3]
        channelData[sample] = fileData[filePosition];
    }
    // [4.4]
    if(filePosition < numSamplesInFile){
        ++filePosition;
    } else {
        filePosition = 0;
    }
}

```


1. We define two constant integer variables: one holds the number of samples in the current audio block, the other the number of samples in the buffer holding the data from our file.

2. This code that deletes all the data from the buffer. This prevents any garbage data making being sent to the soundcard resulting in unwanted noise<sup>[1](#oneliner)</sup>.

3. We should take care that the program doesn't try to read the buffer before it is loaded. We check every execution of the function that is data in our buffer. If there is none we immediately exit or *'return'* from the function. We could also put test `if(fileBuffer.getNumChannels != 0)` and put the rest of the function into the body of that if statement but I find this solution adds a little less clutter.

4. Here is the code that does the actual reading and copying of the samples.
  1. We first notice two nested [`for`](http://en.cppreference.com/w/cpp/language/for) loops. The outer loop iterates through all the samples in our current audio-block and the inner loop iterates through all the channels in our block.
  2. Inside the loops we first make the data for the current channel in the current block and the buffer holding the samples we want to read accessible for writing and reading respectively. Even though JUCE has functions for reading and writing whole blocks of samples 'at once' we do it sample by sample because it makes a lot of things we want to do later much less complex. The methods `getReadPointer` and `getWritePointer` return pointers to the data inside a buffer, these pointers can be used in C++ (and C) like [arrays](https://en.wikibooks.org/wiki/C_Programming/Pointers_and_arrays). Because we are using the pointers in this way we must assure that our index never is out of bounds of the buffer. If we try to read or write a sample outside of the bounds of the buffer the program might crash or output random noise.
  For the `fileBuffer` we also take the [*modulo*](https://en.wikipedia.org/wiki/Modulo_operation) of the number of channels in the block with the number of channels in the `fileBuffer` so that if the `fileBuffer` has less channels than the audio-block (for example when the file we are loading is mono) we never go out of bounds.
  3. In this line the sample at the position `filePosition` in the `fileBuffer` is copied into the buffer `buffer` (which is the current audio-block) at the position `sample`.
  4. After this is done for all channels we check if `filePosition` is smaller than `numSamplesInFile` if it is we increment `filePosition` by one, if it isn't we reset `filePosition` to 0. This makes the file loop.

At this point we should compile again and see if everything is working. Once we open the GUI of the plugin we expect the sample to load and play until we shut the program off.

This is still a pretty useless plugin. It only loads a sound file at a hardcoded path and plays it looping forever. In the next chapter we will extent the functionality of the plugin by implementing a way to load arbitrary sound files via some [sample management](https://github.com/passivist/GRNLR/wiki/07-Sample-Management)
.
___
<a name="oneliner">1</a>: Note that we don't need to put brackets ("{}") around the body of if/else/while or for statements if the body is just one line long.
