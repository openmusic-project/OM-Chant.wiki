OM-Chant allows to control the Chant synthesizer using sequences of "events" generated in visual programs, and converted to continuous control streams in two steps: (1) OM-Chant produces a linear control stream for each of the synthesizer's parameters starting from the sequence of events; and (2) Chant resamples the control streams to produce the interpolated streams used for audio rendering.


In [this paper](https://hal.archives-ouvertes.fr/hal-00959107) we address the case of long sequences of events including temporal overlaps. These sequences can for instance be generated from a score (each note is converted into a FOF event determining a vowel, and a f0 event corresponding to its pitch). We will use the following example (this is a "piano-roll" notation: the blue lines represent durations).

[![](images/transitions/score.png)](images/transitions/sequence.mid)

With non-overlapping tones (events) the control stream would remain consistent (although transitions are not explicitly controlled). The following picture shows how the fundamental frequency values follow each other in the control-parameter file:

![](images/transitions/f01.png)

With overlapping tone (as in the previous score) the control streams for the successive events become conflicting: 

![](images/transitions/f02.png)

**OM-Chant includes a sequence-reduction mechanism implemented through the **CH-TRANSITION** function, which helps handling such situation and control the transition between Chant control events.**

![](images/transitions/transitions.png)

The following strategies can be found in the OM-Chant tutorial patches #31 to #35.

#### Strategy #1: Time-intervals modifications

By restricting the time intervals of the events, we avoid the conflicting regions. Working on the FOF events instead of the F0 curves prevents from time distorsions with the vibrato. _(The picture below is a transition-controller viewing utility. Click on the picture to hear the result)_

[![](images/transitions/time-amp.png)](images/transitions/silence.mp3)
