## Making Plans
Because I started out with a working prototype that had all the functions that I wanted to implement
I first thought about which of these functions I wanted to have in the plugin version of the program
and which I wanted to discard. For me JUCE isn't really a platform I would prototype on *(yet?)* so I
think it's worthwhile to prototype in a more forgiving environment where you don't really have to
worry about small changes breaking everything.

For me this platform was SuperCollider. I have implemented granular synthesizers in PureData and MAX
but chose SuperCollider for it's flexibility and because I suspected it being a little easier to port
to JUCE. SuperCollider is text-based so for me the path to C++ seemed to be a bit shorter.
In hindsight this was only true for some of the very high level functions. A much more important
advantage was that SuperCollider is open source. Because of that I was able to look at solutions to
some programming and signal processing related problems I had no immediate solutions to. Looking
into the SuperCollider source was especially helpful when implementing the grain envelope.

So let's talk a bit about
[the prototype](https://github.com/passivist/GRNLR/wiki/03-The-Prototype) and what I
wanted to accomplish with it before getting into the C++ / JUCE implementation.
