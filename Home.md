# GRNLR
### developing a VST/AU plugin in the JUCE Framework
## Tutorial
This [tutorial](https://github.com/passivist/GRNLR/wiki) assumes that you have
not written any "serious" C++ before but have like me programmed some in artist oriented programming
languages like SuperCollider, Processing, OpenFrameworks or PD/MAX.
It documents my journey from a relatively finished concept and a working prototype in SuperCollider
so I will often reference the process of "porting" the program from SuperCollider to JUCE.

Some knowledge in digital audio might come in handy but I'll try to keep the technical details
as sparse and simple as possible.

### Getting started
JUCE can be obtained from the [JUCE](http://juce.com) Website or from the JUCE
[github project](https://github.com/julianstorer/JUCE).
JUCE is free for open source projects but if you want to keep your source closed you will have to
get a commercial license.
Before starting with this Tutorial I recommend following at least the
["Getting started with the Projucer"](https://www.juce.com/doc/tutorial_new_projucer_project)
tutorial and the
["Create a basic Audio/MIDI plugin Part 1"](https://www.juce.com/doc/tutorial_create_projucer_basic_plugin)
tutorial. For Linux users there is also a handy
[list of all the dependencies you'll need](https://forum.juce.com/t/list-of-juce-dependencies-under-ubuntu-linux/15121).

Once you are comfortable with your IDE of choice and the Projucer as well as the Plugin-Host you can
start by making some plans.

### Making Plans
Because I started out with a working prototype that had all the functions that I wanted to implement
I first thought about which of these functions I wanted to have in the plugin version of the program
and which I wanted to discard. For me JUCE isn't really a platform I would prototype on *(yet?)* so I
think it's worthwhile to prototype in a more forgiving environment where you don't really have to
worry about small changes breaking everything. So let's talk a bit about the prototype and what I
wanted to accomplish with it before getting into the C++ / JUCE implementation.

#### The Prototype
The [SuperCollider](https://github.com/passivist/GRNLR_SC) patch this plugin is based on is split
into four files: ```INIT_GRNLR.scd, GRNLR_GUI.scd, GRNLR_ENGINE.scd, grnlr_synth.scd```.
