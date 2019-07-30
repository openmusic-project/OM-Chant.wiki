
The Chant modules used for the following examples are the FOF generators, which control the formants in the sound spectrum, and the fundamental frequency (called "f0") wich activates these FOF generators. A great deal of complexity can then be programmed in OM, and embedded in the synthesis events (CH-FOF / CH-F0). By generating and mixing Chant-synthesized events, reproductions of "classical" singing voices can be generated, as well as virtual choirs or much more extraneous sounds.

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

### More examples

These examples were produced by R. Foulon in his Master's thesis project: [Etude et implémentation de procédures de contrôle continu pour la synthèse par fonctions d'ondes formantiques](http://articles.ircam.fr/textes/Foulon12a/index.pdf)

_Click on the sonagram pictures to hear the audio results._

#### Voice — Synthetic transitions

These examples were created using the OM-Chant tools in the OpenMusic _maquette_ editor.

<html>
<table>

<tr>
<td width="30%">
<img src="./examples/maquette-morphing-patch.png" width="200em">
</td> 
<td> 
In this example, we create a morphing between a human-sounding vowel, and a harmonic sound. The resolution of the morphing (number of samples) is used to obtain various effects : a regular value, such as of 500 will produce a smooth morphing, whereas a low value like 50 will produce a strange (but interesting) effect. The sound example and the sonogram (which shows an aliasing phenomenon) have been produced with a 50 sample morphing (low resolution). 
<br>
<br><a href="./examples/maquette-morphing.mp3"><img src="examples/maquette-morphing.png" align="center" width="300em"></a>
</td>
</tr>

<tr>
<td>
<img src="./examples/phone-to-voice-patch.png" width="200em">
</td> 
<td> 
In this example, we produced a phone ringtone, which evolves in a female lyric voice. The ringtone has been created using the formant synthesis technique (we basically recreated a phone tone with formants). More and more vibrato is used as the phrase evolves in a human voice. The amount of vibrato is controlled by the height of the f0 modules. 
<br>
<br><a href="./examples/phone-to-voice.mp3"><img src="examples/phone-to-voice.png" align="center" width="300em"></a>
</td>
</tr>

</table>
</html>

#### 3D morphing

<html>
<table>
<tr>
<td width="30%">
<img src="./examples/3dmorphing-patch.png" width="200em">
</td> 
<td> 
In this example, we transform three overlapping ch-fof events, in one morphed event. This morphed event is defined by two BPFs : the first one represents the morphing trajectory between the first and the second events, and the second one between the first morphing and the third event. 
<br>
<br><a href="./examples/3dmorphing.mp3"><img src="examples/3dmorphing.png" align="center" width="300em"></a>
</td>
</tr>

</table>
</html>


#### Rrrrrrr

<html>
<table>
<tr>
<td width="10%">
</td> 
<td> 
 In this example, we create a trilled 'r', with a deccelerando (which is impossible to perform by a human singer). 
<br>
<br><a href="./examples/rrrrrrrrrrr.mp3"><img src="examples/rrrrrrrrrrr.png" align="center" width="300em"></a>
</td>
</tr>

</table>
</html>
