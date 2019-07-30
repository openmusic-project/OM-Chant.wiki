OM-Chant allows to control the Chant synthesizer using sequences of "events" generated in visual programs, and converted to continuous control streams in two steps: (1) OM-Chant produces a linear control stream for each of the synthesizer's parameters starting from the sequence of events; and (2) Chant resamples the control streams to produce the interpolated streams used for audio rendering.


In [this paper](https://hal.archives-ouvertes.fr/hal-00959107) we address the case of long sequences of events including temporal overlaps. These sequences can for instance be generated from a score (each note is converted into a FOF event determining a vowel, and a f0 event corresponding to its pitch). We will use the following example (this is a "piano-roll" notation: the blue lines represent durations).

[![](images/transitions/score.png)](images/transitions/sequence.mid)

With non-overlapping tones (events) the control stream would remain consistent (although transitions are not explicitly controlled). The following picture shows how the fundamental frequency values follow each other in the control-parameter file:

![](images/transitions/f01.png)

With overlapping tone (as in the previous score) the control streams for the successive events become conflicting: 

![](images/transitions/f02.png)

**OM-Chant includes a sequence-reduction mechanism implemented through the **CH-TRANSITION** function, which helps handling such situation and control the transition between Chant control events.**

![](images/transitions/transition-patch.png)

The following strategies can be found in the OM-Chant tutorial patches #31 to #35.

### Strategy #1: Time-intervals modifications

By restricting the time intervals of the events, we avoid the conflicting regions. Working on the FOF events instead of the F0 curves prevents from time distorsions with the vibrato. _(The picture below is a transition-controller viewing utility. Click on the picture to hear the result)_

[![](images/transitions/time-modif-steps.png)](images/transitions/time-modif.mp3)

### Strategy #2: Generation of intermediate events

The production of events in the overlapping intervals permits further possibilities.
We work here on the f0 controller:

![](images/transitions/inter-f0-bpf.png)

We note some artefacts due to (a) time modifications of the vibrato curves and (b) phase discontinuities between the initial and intermediate events.

[![](images/transitions/inter-f0-steps.png)](images/transitions/inter-f0.mp3)

In this other example we use the ***PHONEME*** data structure to describe a particular transition process between FOF events, which (roughly) corresponds to the parameter's profiles for the vocal consonant [m].

![](images/transitions/phoneme-m-patch.png)

We can use this additional rule in the sequence reduction:

[![](images/transitions/inter-phoneme-steps.png)](images/transitions/inter-phoneme.mp3)

### Strategy #3: Merging events

In this third type of transition control, the successive events are cross-faded pairwise in the reduction: 

![](images/transitions/f0-crossfade-bpf.png)

This solution is actually the one giving the best results (even if it is heavier computationally, due to the growing data structure to process in the successive steps of the reduction).

[![](images/transitions/f0-crossfade-steps.png)](images/transitions/f0-crossfade.mp3)

The same principle can apply to the FOF components, for instance using a matrix morphing (see OM-Chant help-patch #37).

![](images/transitions/fof-morphing-patch.png)[![](images/transitions/fof-morphing-steps.png)](images/transitions/fof-morphing.mp3)

The transition control functions used for f0 and FOF processing are independent and freely combinable. 

------

## A "real" example...

<img src="./images/transitions/reorso.png" width="25%">
<br>

This technique has been used for the creation of synthetic sounds and voices in the opera _Re Orso_ by Marco Stroppa. 

<img src="./images/transitions/death-ro-patch.png" align="right" width="35%">

<img src="./images/transitions/death-ro.png" align="left" width="25%">

The passage of the "death of the king" is probably the most spectacular example. In this passage, the FOF events are a progressive transformation from the formants corresponding to a sequence of sung vowels (imitating the dying king's voice) and the numerous and narrow harmonics (or "partials" in terms of spectral analysis) of a bell. The fundamental frequency evolution is a glissando from the original sung pitch to very low frequencies, and is finally perceived as a sequence of pulses exciting the bell resonators.

The precise tuning of the synthesis parameters and the joint controlled transitions in this overall process is performed in a patch which structure is similar to the one seen in the previous examples.


=> Check this [simplified version of the sound](images/transitions/death-ro.mp3), obtained directly from this patch.

Video extract of the corresponding passage performed at the Opéra Comique, Paris.

<html>
<object classid="clsid:02BF25D5-8C17-4B23-BC80-D3488ABDDC6B" codebase="http://www.apple.com/qtactivex/qtplugin.cab" height="300" width="400">
<param name="src" value="http://repmus.ircam.fr/downloads/video/tmp/death-ro.mp4">
<param name="autoplay" value="false">
<embed src="http://repmus.ircam.fr/downloads/video/tmp/death-ro.mp4" height="300" width="400" autoplay="false" pluginspage="http://www.apple.com/quicktime/download/">
</object>
</html>
