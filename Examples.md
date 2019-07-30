OM-Chant allows to control the Chant synthesizer using sequences of "events" generated in visual programs, and converted to continuous control streams in two steps: (1) OM-Chant produces a linear control stream for each of the synthesizer's parameters starting from the sequence of events; and (2) Chant resamples the control streams to produce the interpolated streams used for audio rendering.

The basic controls we use for the following examples are the different "FOFs" which control the formants in the sound spectrum, and the fundamental frequency (called "f0"). A great deal of complexity can then be programmed and embedded in the synthesis events. By generating and mixing Chant-synthesized events, reproductions of "classical" singing voices can be generated, as well as virtual choirs or much more extraneous sounds.




### Examples from OM-Chant tutorials

<html>
<table>

<tr>
<td>
<img src="./examples/random-vowels.png" width="200em">
</td> 
<td> 
<i>OM-Chant tutorial patch #26:</i> 
<br>A random sequence of vowels "sung" by OM-Chant 
<br><a href="./examples/random-vowels.mp3"><img src="examples/hp.png" align="center"></a>
</td>
</tr>

<tr>
<td>
<img src="./examples/vibrato.png" width="200em">
</td> 
<td> 
<i>OM-Chant tutorial patch #16:</i> 
<br>Adding a vibrato to the fundamental frequency makes it more realistic:
<br><a href="./examples/vibrato.mp3"><img src="examples/hp.png" align="center"></a>
</td>
</tr>

<tr>
<td>
<img src="./examples/qon-piano.png" width="200em">
</td> 
<td> 
<i>OM-Chant tutorial patch #28:</i> 
<br>The classical example of the <i>Queen of the night</i> by W.A. Mozart (MIDI piano + OM-Chant-synthesized voice)
<br><a href="./examples/qon-piano.mp3"><img src="examples/hp.png" align="center"></a>
</td>
</tr>

<tr>
<td>
<img src="./examples/bear.png" width="200em">
</td> 
<td> 
<i>OM-Chant tutorial patches #22 & #21:</i> 
<br>Other synthesis patches including FOF and f0 events each initialized with complex data: 
<br><a href="./examples/bear.mp3"><img src="examples/hp.png" align="center"></a>
<br><a href="./examples/resonances.mp3"><img src="examples/hp.png" align="center"></a>
<br><br>
<i>OM-Chant tutorial patch #40:</i> 
<br>A virtual choir merging several simple Chant voices: 
<br><a href="./examples/chant-mix.mp3"><img src="examples/hp.png" align="center"></a>
</td>
</tr>

</table>
</html>