OM-Chant allows to control the Chant synthesizer using sequences of "events" generated in visual programs, and converted to continuous control streams in two steps: (1) OM-Chant produces a linear control stream for each of the synthesizer's parameters starting from the sequence of events; and (2) Chant resamples the control streams to produce the interpolated streams used for audio rendering.

The basic controls we use for the following examples are the different "FOFs" which control the formants in the sound spectrum, and the fundamental frequency (called "f0"). A great deal of complexity can then be programmed and embedded in the synthesis events. By generating and mixing Chant-synthesized events, reproductions of "classical" singing voices can be generated, as well as virtual choirs or much more extraneous sounds.

<html>
<script src="http://api.html5media.info/1.1.8/html5media.min.js"></script>
</html>

### Examples from OM-Chant tutorials

<html>
<table>
<tr>
<td><img src="./examples/random-vowels.png" width="200em"><td> 
<td> A random sequence of vowels "sung" by OM-Chant 
<br> <i>[see OM-Chant tutorial patch #26]</i> 
<br><br> 
<audio src="./examples/random-vowels.mp3" controls preload>
</audio>
</td>
</tr>
</table>
</html>