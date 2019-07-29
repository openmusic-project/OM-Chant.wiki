The Chant synthesizer in its current and most recent version is controlled by a stream of structured parameter frames formatted as an [SDIF](http://sdif.sourceforge.net/) file.

The full descriptipon of the Chant control protocol and its SDIF-encoding are not easy to find:    
[http://recherche.ircam.fr/anasyn/sdif/SdifNormDoc.html](http://recherche.ircam.fr/anasyn/sdif/SdifNormDoc.html)

Here are reported some useful information:

### Predefined Matrix Types 

  * **1FQ0**	fundamental Frequency or excitation of a bank of fofs
  * **1FOF**	"Forme d'Onde Formantique"
  * **1CHA**	Channels
  * **1RES**	Resonnant Filters
  * **1DIS**	Distribution of a random process



        1FQ0    {Frequency, Mode, Hit}
            Frequency  : Fundamental frequency of a bank of fofs >0.(Hz).    
            Mode       : Mode of excitation (0: Frequency, 1:Hit, 2:Both).    
            Hit        : Excitation (Dirac) over a precise time (0: no excitation, 1: excitation).   

        1FOF	{Frequency, Amplitude, BandWidth, Tex, DebAtt, Atten, Phase}
            Frequency  : Frequency of the fof >0. (Hz).
            Amplitude  : Lineary amplitude of the envelope of the fof.
            BandWidth  : Bandwidth of Fof >0. (Hz).
            Tex        : Time of exitation >0. (seconds).
            DebAtt     : Moment of beginning of the attenuation of the envelope >0. (seconds).
            Atten      : Duration of the attenuation >0. (seconds).
            Phase      : Phase of the sinusoid of the fof 0. with 2pi rad.

         1CHA	{Channel1, Channel2, Channel3, Channel4}
             ChannelX   : Linear amplitude on the Channel X >0..
             If there is more than 4 channels, it is enough to have types declaration frame
             and to make a completion of 1CHA: 1MTD 1CHA { Channel5, Channel6 } One
             can thus add the channels one as many than one wishes it.

        1RES	{Frequency, Amplitude, BandWidth, Saliance, Correction}
            Frequency  : Frequency of the resonant filter.
            Amplitude  : Lineary amplitude of the Filter.
            BandWidth  : Bandwidth of the Filter >0. (Hz).
            Saliance   : percentage of error of the parameters 0. - 100.
            Correction : automatic correction of the amplitude compared to other parameters 0. to 1. 
 
        1DIS	{Distribution, Amplitude}
            Distribution : type of distribution (not yet definite but 0 means equi-distributed)
            Amplitude    : variance of the random process (amplitude). This type can be completed by higher order variances. 
  
### Predefined Frame Types

  * **1FOB**	FOFs bank
  * **1REB**	Resonnant filters bank
  * **1NOI**	Noise


        1FOB
        {
            1FQ0  PitchModeHit;
            1FOF  Formants;
            1CHA  FormantsChannels;
         }
        PitchModeHit     : excitation of the fofbank. Only 1 row by frame 1FOB.
        Formants         : parameters of the envelopes of fof.
        FormantsChannels : amplitude of output of the fofs on each channel.

        1REB
        {
            1RES  Filters;
            1CHA  FiltersChannels;
        }
        Filters: paramameters of the filters.
        Filterschannels: amplitude of output of the filters on each channel.

        1NOI
        {
            1DIS  NoiseInfo;
        }
        NoiseInfo : Noise parameters.


#### StreamID TreeWay for the Chant program 

The TreeWay field of StreamID does not have an absolute definition. Its interpretation depends on the Source field which represents the type of TreeWay which follows it. Only format envisaged is that TreeWay must have the pace of a URL.

Chant library can interpret of StreamID whose Source field is 'Chant' and where the TreeWay field follows this format:

        <PatchType>/<NumPatch>/<ObjType>/<NumObj> /<NbSubObjt>/<StartTime>/<EndTime>[/"<SoundFileName>"]

([ ] means here "eventually", Obj: Object, Num: Number, Nb: Numbers ).

### Description of each element of TreeWay

   * _PatchType_: It is the predefined type of patch in Chant to which belongs the indexed object. The possible values are Patch0, Patch1, ..., Patch10, (November98).
   * _NumPatch_:Number which refers the patch among all patchs in the same type. One can control several patch of the Patch0 type. The first will have NumPatch=1 and second NumPatch=2...
   * _ObjType_: A Chant patch is an assembly of objects of different types. ObjType represents the type of the indexed object. The recognized types are: 'FOB', 'REB', 'NOI' and 'SND'. The three first are also predefined frames types signatures without version. Then, there is a link between the object type in TreeWay and the frame type which makes it possible to make move this object.
   * _NumObj_: If a patch contains several objects of same type, it is necessary to be able to refer each one of them. Then, NumObj determines which object of ObjType type frame addresses itself. The number has a very precise meaning for the patch connection. Also, the predefined patchs are fixed, one cannot have NumObj=3 if the patch contains only two objects. (cf. Exemple below).
   * _NbSubObj_: Maximum Numbers of sub-objects of the object indexed by StreamID. For a bank of FOFs, it is typically the number of FOFs maximum of the bank (in the same way for the banks of filters). The objects typified by 'NOI' or 'SND' are the noise and the files sounds. They do not have sub-objects. In this case NbSubObj=0.
   * _StartTime_ and _EndTime_: They are times of beginning and end of the object.
   * _SoundFileName_: This TreeWay element must be in TreeWay only for a 'SND' object. It contains the name of the sound file referred by this object. The only constraint is the name placed between '"' must not contains characters ';' and '"'.


### Patch types

There exist 11 different patches (= configurations of the synthesizer's module) in the current Chant implementation:


![patch0](./images/patch0.gif)
![patch1](./images/patch1.gif)
![patch2](./images/patch2.gif)
![patch3](./images/patch3.gif)
![patch4](./images/patch4.gif)
![patch5](./images/patch5.gif)
![patch6](./images/patch6.gif)
![patch7](./images/patch7.gif)
![patch8](./images/patch8.gif)
![patch9](./images/patch9.gif)
![patch10](./images/patch10.gif)


### Example

Let us take an example of the very general type of patch.

{{ :bresson:projects:chant:patchexemple.gif }}

Each object type of Chant is represented here. This patch type is only one example and does not exist like predefined patch type.

There are 2 banks of filters. This will utilize the number of the object (on the right names on the diagram). Indeed, the bank of filter whose number is 1 corresponds to the bank which filters only the bank of FOFs. Bank 2 corresponds to that which filters all the objects. Follows for example the patch StreamIDs.

<code>
1IDS  (...)
{
  145   Chant:PatchTypeExample/1/FOB/1/23/0./5.;
  7     Chant:PatchTypeExample/1/REB/1/45/0./5.;
  32    Chant:PatchTypeExample/1/NOI/1/0/0./6.;
  12    Chant:PatchTypeExample/1/SND/1/0/0./6./"./snd/file.sf.rs";
  122   Chant:PatchTypeExample/1/REB/2/85/0./6.;
} (padding)
</code>

NumID are independants. They must only be single. The number of sub-object, times of ends and beginning are also independent for each object. The object of NumID 7 is the bank of filters 1 of the patch. Then, it filters only the bank of FOFs. The object of NumID 122 is the bank of filters 2 which filters the bank of FOFs, the noise and the file sound.
To have another StreamID:
<code>
123 Chant:PatchTypeExemple/1/REB/3/85/0./6.;
</code>
does not allow to have a third bank of filters, because a type of patch is fixed. Moreover, if it misses one of the components of the patch, then this patch will not appears in the synthesis. //A patch must be complete to be computed.//

Stream ID SND of Patch2 contains the name of a sound file to filter. However, there is neither matrix, nor frame associated with this object.

<code>
Stream ID Example for a Patch1 :
  1	Chant:Patch1/1/FOB/1/4/0./1.;
  2	Chant:Patch1/1/REB/1/5/0./1.;
  3	Chant:Patch1/1/NOI/1/0/0./1.;   // a noise doesn't have sub-object.


another Patch1:
  4	Chant:Patch1/2/FOB/1/3/2./5.;
  5	Chant:Patch1/2/REB/1/8/2./5.;
  6	Chant:Patch1/2/NOI/1/0/2./5.;


Patch2:
  7	Chant:Patch2/1/NOI/1/0/0./4.;
  8	Chant:Patch2/1/REB/1/5/0./5.;
  9	Chant:Patch2/1/SND/1/0/0./4./"filename";
 </code>

