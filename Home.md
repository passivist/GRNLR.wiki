# GRNLR
### developing a VST/AU plugin in the JUCE Framework
## About the Tutorial
This [tutorial](https://github.com/passivist/GRNLR/wiki) assumes that you have not written any "serious" C++ before but have like me programmed some in artist oriented programming languages like SuperCollider, Processing, OpenFrameworks or PD/MAX. The Tutorial isn't really an in depth C++ tutorial which I don't want and am not qualified to write. Since I am not really a very skilled or experienced C++ programmer it is not an authoritative guide but rather a look at a learning process from within. It documents my journey from a relatively finished concept and prototype in SuperCollider to a working VST/AU plugin. So I will often reference the process of "porting" the program from SuperCollider to JUCE.

Some knowledge in digital audio might come in handy but I'll try to keep the technical details as sparse and simple as possible.

You can read about [getting started here](https://github.com/passivist/GRNLR/wiki/01-Getting-Started)

## About granular synthesis
Granular synthesis is a form of sound synthesis in which very short sounds called grains are arranged into a more or less continuous stream of sound. The notion of discrete sound particles was first introduced by Dennis Gabor (1900 - 1979) in an attempt to devise a way to analyze sound. The first musical works working with the technique were composed by Iannis Xenakis (1922 - 2001) influencing composers like Horacio Vaggione or Curtis Roads.
