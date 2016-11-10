# GRNLR - developing a granular synthesis VST/AU plugin with the JUCE framework
## About the Tutorial
This [tutorial](https://github.com/passivist/GRNLR/wiki) assumes that you have not written any "serious" C++ before but have like me programmed some in artist oriented programming languages like SuperCollider, Processing, OpenFrameworks or PD/MAX. This isn't really an in depth C++ tutorial. Which I don't want and am not qualified to write. Since I am not really a very skilled or experienced C++ programmer it is not an authoritative guide but rather a look at my own learning process. It documents my journey, from a relatively finished concept and prototype in SuperCollider, to a working VST/AU plugin. So I will sometimes reference the process of "porting" the program from SuperCollider to JUCE.

Some knowledge in digital audio might come in handy but I'll try to keep the technical details as sparse and simple as possible.

## About granular synthesis
Granular synthesis is a form of sound synthesis in which very short sounds called grains are arranged into a more or less continuous stream of sound. The notion of discrete sound particles was first introduced by Dennis Gabor (1900 - 1979) in an attempt to devise a way to analyze sound. The first musical works working with the technique were composed by Iannis Xenakis (1922 - 2001) influencing composers like Horacio Vaggione or Curtis Roads. I recommend that if you want to learn more about granular synthesis you read Curtis Roads excellent book ["Microsound"](https://mitpress.mit.edu/books/microsound).

## Getting started
JUCE can be obtained from the [JUCE](http://juce.com) Website or from the JUCE [github project](https://github.com/julianstorer/JUCE). JUCE is free for open source projects but if you want to keep your source closed you will have to get a commercial license. Before starting with this Tutorial I recommend following at least the ["Getting started with the Projucer"](https://www.juce.com/doc/tutorial_new_projucer_project) tutorial and the ["Create a basic Audio/MIDI plugin Part 1"](https://www.juce.com/doc/tutorial_create_projucer_basic_plugin) tutorial. For Linux users there is also a handy [list of all the dependencies you'll need](https://forum.juce.com/t/list-of-juce-dependencies-under-ubuntu-linux/15121).

If you want to learn a bit of C++ beforehand I can recommend this ["LearnCpp.com" ](http://www.learncpp.com/) tutorial as well as [cplusplus.com](http://www.cplusplus.com/) as a general resource. There are also tons of books on C++! There is a very thorough post on [stackoverflow listing all the best C++ books](http://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list). [Stackoverflow](http://stackoverflow.com) is in general a very good resource to looking up programming related questions!

Once you are comfortable with your IDE of choice and the Projucer as well as the Plugin-Host you can start by making some plans.

## Making Plans
Because I started out with a working prototype that had all the features that I wanted to implement, I first thought about which of these features I wanted to have in the plugin version of the program and which I wanted to discard. For me JUCE isn't really a platform I would prototype on *(yet?)*. So I think it is worthwhile to prototype in a more forgiving environment where you don't really have to worry about small changes breaking everything.

For me this platform was SuperCollider. I have implemented granular synthesizers in PureData and MAX but chose SuperCollider for it's flexibility. I also suspected it being a little easier to port to JUCE. SuperCollider is text based, unlike PD/MAX which use graphic patching, so for me the path to C++ seemed to be a bit shorter. While it wasn't really possible to use much of the code I wrote for the prototype myself, a much more important advantage was that SuperCollider is open source. Because the source code is freely available I was able to look at solutions to some programming and signal processing related problems I had no immediate or obvious solutions to. Looking into the SuperCollider source was especially helpful when implementing the grain envelope and more technical DSP problems like interpolation.

[<<< last Chapter](https://github.com/passivist/GRNLR/wiki/Home)
[next Chapter >>>](https://github.com/passivist/GRNLR/wiki/The-Prototype)
