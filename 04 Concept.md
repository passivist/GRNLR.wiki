# Concept
In this paragraph I will try to lay out my initial concept which went into writing the instrument. I
will point out differences between the plugin and the prototype when necessary.

What I set out to do was to design a flexible but simple to control and understand granular
instrument. The instrument should be sample based and allow for both steady grain streams and
scattered clouds.

## About sounds, sets and boundaries
*"To pick up a gold-tipped fountain pen and inscribe a treble clef and key signature on onionskin
staff paper is to import a system of composition." - Curtis Roads (Microsound)*

if A is a set of all possible sounds and B is a set of all sounds that can be
produced by the instrument then B ⊂ A (B is a subset of A). If C is a set of all the sounds that
make up a specific composition using the instrument then C ⊂ B.

When thinking about instrument design and composition in this way they both describe a subtractive
process of reducing a larger set of sounds to a smaller subset of the larger set.
composition employs the additional process of giving the sounds a temporal order, or a place in
time. the available options for the temporal order are also influenced by the design of the
instrument. for example at a certain speed it becomes impossible for a tuba player to play large
jumps in intervals resulting in the sound of a 32th tremolo over two octaves at 250bpm is not
available in the set of sounds used in the context of acoustic  traditional western music.

in traditional music (especially the orchestra) this narrowing of possibilities (at least when   
thinking about sound) is in part dictated by physics and determined by a long evolutionary
process. With composers and instrument makers making small changes and
inventions of new instruments adding new sounds to the orchestral palette.

in electronic music this process happens much more quickly and the distinction between instrument
maker and composer / performer blurs.
because of this I think it is very fruitful to think about the implications of instrument design
for composition and how the two are interconnected in electronic music.

## Sample based synthesis
Perhaps the most important decision regarding the design of the instrument is that it is sample
based. So rather than synthesizing completely new sounds the instrument recontextualises and masks
the material. The selection of the source material is the most important decision to make while
composing. The materials timbre and (micro-)structure are the foundation of the sonic process.

Depending on how strong the identity of the material is and how the parameters of the instrument
are set the material is more or less identifiable. One can think of the mask having more or less
holes giving the material a chance to shine through.

## Parameters of granular synthesis
When developing the prototype especially while playing around with it before I implemented the GUI
a number of parameters concerning the single grains that seemed useful started to emerge:
 * duration (or: inter onset-time between grains could also be described as frequency of grain
  creation but I felt that would have been to closely associated with pitch)
 * length
 * transposition
 * grain-envelope
 * amplitude
 * timbre

### Inter Onset Time / Duration
The length of time between the creation of one grain and the next is called duration in my
implementation. It interacts with the next parameter "density" to also define the length of a
grain.

### Length / Density
The length of the grains is defined as `duration * density`. In practice density defines the
average number of grains playing no matter if the duration is short or long. This represents a level
of abstraction from the low level parameters of length and duration which aren't necessarily
meaningful in the context of real time use.

The definition of length in that way also simplifies the management of the grains in the
implementation because we know roughly how many grains will be playing at any moment. Because of
this I was able to set the boundaries for the two parameters "duration" and "density" much more
freely than otherwise.

Imagine we trigger grains for 1 second. A new grain is created every 1ms (the smallest
possible value in my implementation) and each grain is 2000ms long (much larger values are possible
in GRNLR when the duration is greater). After the 1 second we have 1000 grains playing. My
implementation is certainly not efficient enough (or my computer fast enough) to handle that amount
of playing grains. When the length is defined as a multiple of the duration however we know even for
edge cases that we won't be producing far too many grains. This enables us to set the boundaries for
the parameters much more generously. By testing I determined that a density of 80 (the length of
of the grain is 80 times the duration) worked fairly well and didn't limit the sonic flexibility of
the plugin too much.

### Pitch / Chords
The pitch of the grains can be manipulated in two ways. With the "transposition" control the pitch
can be changed from down 2 octaves to up 2 octaves continuously. The pitch can also be controlled
with MIDI Note input.

Using MIDI input it is also possible to play polyphonically. The processing however isn't done in
parallel. When more then one note is pressed on the keyboard the plugin creates grains with a pitch
value randomly chosen from the pressed keys. This way of handling "polyphony" ensures that the
amount of grains (and thus the density of the sound) doesn't change when playing different amount of
notes at once.
As a side effect low settings for the density control and medium setting for the duration result
in randomly arpeggiated grains and high values for density result in a very full chord sound.

### Envelope
Rather than implementing a specific kind of envelope (like a hanning or cosine window) standard for
granular synthesis I wanted for the synthesizer to have a variable grain envelope.
Lacking a filter (at least the JUCE version) the envelope is a important tool for sculpting the
timbre of the resulting sound especially at small grain sizes where the amplitude modulation effects
of the envelope become more pronounced.

In the SuperCollider version the envelope is a 4-point envelope function. The first and the last
point are set to a fixed position (start and end) and amplitude (zero) while the points in the
middle can be freely set in amplitude or position (as long as they don't pass each other).

In the JUCE version I decided to implement the envelope in a way that is a bit faster to control
and easier to program (not needing a fancy GUI). Additionally it covers most of the ground that the
SuperCollider implementation but omits some settings I never found myself using anyway.

This envelope has three parameters: `center`, `sustain` and `curve`.
`sustain` controls how much of the envelope the level is held at 1 (so for example at a sustain of
0.5 the envelope would have the level 1 for half of the duration of the grain).
`center` governs the relationship between the attack, release and sustain of the envelope. The
attack of the envelope is defined as `(1 - sustain) * center` and the release as `sustain + attack`.
The `curve` parameter sets the curvature of the attack and release segments: negative values curve
the segments upward, positive values curve them downward.

Here are some examples of different envelope settings and their resulting envelopes:

* center: 0.5, sustain: 0, curve: 0
![env cent:0.5 sus:0 cur:0](http://raffaelseyfried.de/GRNLR/Envelope/Env_cent0.5_sus0_cur0.png)

* center: 0.5, sustain: 0.5, curve: 0
![env cent:0.5 sus:0.5 cur:0](http://raffaelseyfried.de/GRNLR/Envelope/Env_cent0.5_sus0.5_cur0.png)

* center: 0, sustain: 0, curve: 0
![env cent:0.5 sus:0.5 cur:0](http://raffaelseyfried.de/GRNLR/Envelope/Env_cent0_sus0_cur0.png)

* center: 1, sustain: 0, curve: 3
![env cent:1 sus:0.5 cur:3](http://raffaelseyfried.de/GRNLR/Envelope/Env_cent1_sus0_cur_neg.png)

* center: 1, sustain: 0, curve: -3
![env cent:1 sus:0.5 cur:3](http://raffaelseyfried.de/GRNLR/Envelope/Env_cent1_sus0_cur_pos.png)

### Amplitude
The Amplitude can be set for all future grains via the volume control or randomized resulting in a
rougher more disjointed sound.
