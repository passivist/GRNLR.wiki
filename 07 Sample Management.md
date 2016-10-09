# Sample Management
Now that we know loading and playing of audio works in principle we can think a bit about making the process more robust and flexible. In this chapter some concepts such as classes, threads and thread-safe techniques are introduced. This chapter is based on this [tutorial](https://www.juce.com/doc/tutorial_looping_audio_sample_buffer_advanced) which I used to learn how to make loading sound files work in the plugin.

Before we get into rewriting the loading functions we'll start by doing a preliminary exercise on writing [classes](http://www.learncpp.com/cpp-tutorial/82-classes-and-class-members/): the encapsulation of our processing function in a custom class. This class will be called `Grain` and over the next few chapters we will fill it with all the functionality we'll eventually need to do granular synthesis.

Classes are blueprints for [objects](https://en.wikipedia.org/wiki/Object_(computer_science)) and are made up of member variables (or attributes) and member functions (or methods). Our `Grain` class will encapsulate all the variables and functions that are necessary to play a single grain.

## Grain Class
The `Grain` class will live in it's own header file so it's a little easier to read and reuse. New files are best added to the project with the Projucer:

![adding header](http://raffaelseyfried.de/GRNLR/SamplePlayer/adding_header.png)

You need to re-save the Projucer project for the file to appear in your IDE.
Now we need to add a `include` statement to the file "PluginProcessor.h":
```C++
#include "Grain.h"
```

When implementing a class it is always a good idea to take a moment and think about what information should be stored in that class. For now it will just be one function which takes two buffers as arguments and writes a sample at a specific position (which is also passed as an argument) from one buffer into the other. We could also imagine the class holding it's own information about the position from which to read but for reasons that we will go into in the next chapter I implemented the plugin with a "global" position from which everything derives.

Starting out our `Grain` class will look like this:
```C++
class Grain
{
// [1]
public:
    Grain(){};
    ~Grain(){};
    // [2.1]
    void process (AudioSampleBuffer& currentBlock, AudioSampleBuffer& fileBuffer, int numChannels, int blockNumSamples, int fileNumSamples, int time)
    {
        // [2.2]
        for(int channel=0; channel<numChannels; ++channel){
            float* channelData = currentBlock.getWritePointer(channel);
            const float* fileData = fileBuffer.getReadPointer(channel%fileBuffer.getNumChannels());
            
            // [2.3]
            channelData[time%blockNumSamples] = fileData[time%fileNumSamples];
        }
    }
};
```

1. At the top of the class we see the access specifier `public` and the (empty) constructor and deconstructor.
2. This is the `process` member function. It is basically the `processBlock` function we wrote at the end of the last chapter with some changes:
  1. The function now takes a few more arguments:
    - The `AudioSampleBuffer` is now called `currentBlock` to make the code more readable.
    - The second argument is a reference to a second buffer, here we will pass the buffer that holds  the data in our sound file in.
    - We also have arguments for the number of channels and the number of samples in the block and in the loaded file. This function will be executed every sample (and later more than once for every sample). We don't expect these values to change much so we pass them in.
    - the last argument is an integer called `time` from which we will derive the position to read from.
  2. We are now only iterating over the channels because the function will be called every sample from the `processBlock` function in the `AudioProcessor`.
  3. We are now using the function argument `time` instead of the `filePosition` variable.

## Changes to the AudioProcessor
First we'll delete the `filePosition` variable and substitute it with new variable `int time` in the header of the `PluginProcessor` class and declare a variable `Grain grain`. Both of these variables are then defined in the `PluginProcessor` constructor:

```C++
GrrnlrrAudioProcessor::GrrnlrrAudioProcessor()
{
    time = 0;
    Grain grain = *new Grain();
}
```

Our updated `processBlock` function looks like this:
``` C++
void GrrnlrrAudioProcessor::processBlock (AudioSampleBuffer& buffer, MidiBuffer& midiMessages)
{
    const int numSamplesInBlock = buffer.getNumSamples();
    const int numSamplesInFile  = fileBuffer.getNumSamples();
    
    for (int i = getTotalNumInputChannels(); i < getTotalNumOutputChannels(); ++i)
        buffer.clear (i, 0, buffer.getNumSamples());
    
    // return from the function if there's nothing in our buffer
    if(fileBuffer.getNumSamples() == 0) return;
    
    for (int i=0; i<numSamplesInBlock; ++i){
        grain.process(buffer, fileBuffer, buffer.getNumChannels(), numSamplesInBlock, numSamplesInFile, time); // [1]
        ++time; // [2]
    }
}
```

1. We here access the member function `process` of the grain object that we just wrote.
2. We increment the time by 1 every sample.

At this point one should once again compile and test if everything works!

## Threads
### Adding a thread
[Threads](https://en.wikipedia.org/wiki/Thread_(computing)) allow the simultaneous execution of two processes on the same CPU. Our program as it is implemented right now will be blocked for the duration of loading the sound file. This can be quite long depending on the size of the file and the speed of the system. In general we want to avoid this kind of behavior we want the user to still be able to interact with the GUI while loading the file for example. It is sensible to run the function that is doing the loading on a different background thread.

In JUCE the objects `AudioProcessor` and `AudioProcessorEditor` are already running on two seperate threads (called the audio and the messaging-thread) already. We can also implement a background thread on each of these objects by making the class inherit from the `Thread` class. For loading the buffer we will implement a background thread for the `AudioProcessorEditor` object. We do that by adding `Thread` to the list of classes `AudioProcessorEditor` inherits from:

```C++
class GrrnlrrAudioProcessorEditor  : public AudioProcessorEditor,
                                     public Thread
```

As discussed before we sometimes have to implement virtual functions when we inherit from a class. To find out which functions we can take a look at the file with the class definition for `Thread`. All the definitions for the JUCE classes live in the 'modules' folder in the JUCE directory. This particular file can be found at `modules/juce_core/library`. A lot of IDEs also have a feature look up definitions for classes:

![jump to definition xcode](http://raffaelseyfried.de/GRNLR/SamplePlayer/jump_to_definition_mac.png)

This is some of the information we find in the file 'thread.h':

```C++
/**
    Encapsulates a thread.

    Subclasses derive from Thread and implement the run() method, in which they
    do their business. The thread can then be started with the startThread() method
    and controlled with various other methods.

    This class also contains some thread-related static methods, such
    as sleep(), yield(), getCurrentThreadId() etc.

    @see CriticalSection, WaitableEvent, Process, ThreadWithProgressWindow,
         MessageManagerLock
*/
```

We can see that we have to implement the `run()` method. To do that we first declare it in the header of the `AudioProcessorEditor` class:
```C++
void run() override;
```

We also define the function:
```C++
void GrrnlrrAudioProcessorEditor::run()
{
    
}
```

We also have to initialize the thread in the constructors initializer list, start it in the constructors body and stop it in the deconstructor:
```C++
GrrnlrrAudioProcessorEditor::GrrnlrrAudioProcessorEditor (GrrnlrrAudioProcessor& p)
    : AudioProcessorEditor (&p), Thread("sample loading thread"), processor (p)
{
    
    formatManager.registerBasicFormats();
    startThread();
    
    String path = "/Users/raffaelseyfried/dev/eigene/GRRNLRR/Resources/Piano_D11_High.wav";
    loadSample(path);
    
    setSize (400, 300);
}

GrrnlrrAudioProcessorEditor::~GrrnlrrAudioProcessorEditor()
{
    stopThread(4000);
}
```

Note what we give the thread a name when we initialize it. This is quite useful for debugging purposes. This is a good point to recompile and see if everything is still working.

## Checking the status of buffers
What we want to implement now is an algorithm that checks in a predefined interval if a buffer needs to be loaded or deleted. To achieve this we declare two more functions in the `AudioProcessorEditor` class:
```C++
void checkForPathToOpen();
void checkForBuffersToFree();
```
The loop we want to have in the end can be sketched out like this:
![run loop](http://raffaelseyfried.de/GRNLR/SamplePlayer/Struktur_Threads.png)

The `run` function first checks if the thread the function is running on is currently in the process of shutting down. If that's not the case `checkForPathToOpen` is called. `checkForPathToOpen` checks if there is a path to load a sample with. If there is then `loadSample` is called. Afterwards `checkForBuffersToFree` is called. This functions deletes any buffers that are not needed anymore. The `run` function looks like this:
```C++
void GrrnlrrAudioProcessorEditor::run()
{
    while(! threadShouldExit()){
        checkForPathToOpen();
        checkForBuffersToFree();
        wait(500);
    }
}
```

The exclamation mark (!) is a logical negation, changing true to false and false to true for boolean values. In this case it negates the bool `threadShouldExit` returns. So while the thread should *not* exit the run functions loops. The `wait(int)` causes the thread from which the function is called to wait for the time in millisecond specified by the first arguement.  

## ReferenceCountedBuffer class

## Thread-Safe loading of the sample

## A first button
