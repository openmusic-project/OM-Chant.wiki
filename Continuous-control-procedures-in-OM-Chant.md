
Raphaël Foulon's Master thesis ([Etude et implémentation de procédures de contrôle continu pour la synthèse par fonctions d'ondes formantiques](http://articles.ircam.fr/textes/Foulon12a/index.pdf)) proposes several options to deal with transitions and intermediate states for the modeling of sung voice and extended sounds.

In the 2.0 version of the OM-Chant library, several classes and functions have been designed to imitate vocal phenomenons linked to the vocal model, especially the consonants and the "vocal articulations". These tools allow the user to create transitions and morphing processes between successive ch-fof events.
   
### Adding transitions bewteen two CH-FOF events

The function **gen-inter-fof** takes two ch-fof events, and produces a new one which represents the transition between the first ones.
The transition is created following a "transition profile", stored in a **fmt-profile** object.
A **fmt-profile** object is a matrix, which stores a set of curves representing the evolution of formantic parameters over time (during the transition), and an interpolation curve to morph the transition from the first CH-FOF event to the second one.

The transition event itself will take place :
  * in the gap bewteen the two events, if they are distant.
  * on the portion where the two events are overlapping, if it's the case.
  * before the second event, with a duration fixed by the user

{{ :foulon:om-chant:cases.png?460 |}}


This function can be used with the "ch-transition" tool, to create transitions within a stream of ch-fof events. In such a case, a "dictionary patch" can be used to store the different transition profiles.

{{ :foulon:om-chant:foftrans.png?360 | }}



=== Morphing ch-fof events ===

The function "fof-morph" creates an non-linear interpolation (morphing) between the formantic parameters of two (or more) ch-fof events. The morphing is effective on the portion where the ch-fof events are overlapping.
Two bpfs events are given as an input to determine the "morphing profile". If two events are overlapping, only the first one is used, and if three events are overlapping, both will define the morphing profile (in this case, we use the term "3D morphing").


{{ :foulon:om-chant:morph.png?400 |}}


=== Using the OM maquettes to create event sequences ===

We have designed several tools which help the user to define a sequence of events in the "maquettes" environment.
These tools help the user to create temporalboxes representing the fof and f0 events. 
This way, basic events such as constant f0, f0 with vibrato/jitter, fofs, fof morphing, etc. can be created and moved within a maquette, to produce complex processes such as a vocal phrase.

{{:foulon:om-chant:maquetteall.png?400|}}
{{ :foulon:om-chant:maq-morph.png?470|}}


Some functions allow the user to generate a maquette, containing event modules, with high-level musical structures, such as chord-seqs, and a module database.

{{ :foulon:om-chant:make-maq.png?350 |}}




