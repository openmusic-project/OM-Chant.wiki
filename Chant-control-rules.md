The original Chant project yielded to the constitution of a number of "rules" for the control of the Chant synthesizer modules. 
Some of them were implemented and documented in the original [Chant manual](https://nubo.ircam.fr/index.php/s/kNkp3F9ttpMcaNt) (1985). 

The **experimentation, referencing and formalization of rules and knowledge for the control of Chant** is an important part of this project. Some rules have been implemented already:

  * ***Autoamp***: calculates the amplitude of the formants depending on the frequencies and bandwidths, taking into account the interactions between formants (reinforcement of the amplitudes of formants approaching one another).
  * ***fcomp***: calculates the amplitude of a complement formant to be added to the spectrum, in order to reinforce the first formant of a spectrum, the fundamental partial and the low register.
  * **autobw**: calculates the bandwidth of the formants depending on the frequencies for more realistic results.
  * ***cslope***: adjusts the spectrum (frequencies and amplitudes of formants) in relation to the dynamic amplitude of the sound, the type of voice, and the fundamental frequency.
  * ***autobend***: adjusts the frequencies of the formants depending on the fundamental frequency.
  * ***autotex**: calculates the FOF 'tex' parameter (excitation time) from the bandwidth and skirt width of a formant.
  * ***spcor***: adjusts the formants amplitudes according to the duration of the attacks of the FOFs and the bandwidths of the respective formants.

The analysis of existing sounds is another way of trying to extract spectral and formatic behaviours that can be implemented as control rules for FOF sound synthesis. 
This is part of the xork carried out by R. Foulon in his Master's thesis (2012), also reported in the following paper (in French): 
  * Foulon, R., Bresson, J. [Un modèle de contrôle pour la synthèse par fonctions d'ondes formantiques avec OM-Chant](https://hal.archives-ouvertes.fr/hal-01156651v2). Journées d'Informatique Musicale, Saint-Denis, France, 2013.

