
Raphaël Foulon's Master thesis ([Etude et implémentation de procédures de contrôle continu pour la synthèse par fonctions d'ondes formantiques](http://articles.ircam.fr/textes/Foulon12a/index.pdf)) proposes several options to deal with transitions and intermediate states for the modeling of sung voice and extended sounds.

In the 2.0 version of the OM-Chant library, several classes and functions have been designed to imitate vocal phenomenons linked to the vocal model, especially the consonants and the "vocal articulations". These tools allow the user to create transitions and morphing processes between successive ch-fof events.
   
### Adding transitions bewteen two CH-FOF events

The function **gen-inter-fof** takes two ch-fof events, and produces a new one which represents the transition between the first ones.
The transition is created following a "transition profile", stored in a **phoneme** object.
A **phoneme** object is a matrix, which stores a set of curves representing the evolution of formantic parameters over time (during the transition), and an interpolation curve to morph the transition from the first CH-FOF event to the second one.

![phoneme](images/phoneme.png)

The transition event itself will take place :
  * in the gap bewteen the two events, if they are distant.
  * on the portion where the two events are overlapping, if it's the case.
  * before the second event, with a duration fixed by the user

![cases](images/cases.png)

This function can be used with the **ch-transition** tool, to create transitions within a stream of CH-FOF events.



### Morphing CH-FOF events

The function **fof-morph** creates an non-linear interpolation (morphing) between the formantic parameters of two (or more) CH-FOF events. The morphing is effective on the portion where the CH-FOF events are overlapping.
Two BPFs events are given as an input to determine the "morphing profile". If two events are overlapping, only the first one is used, and if three events are overlapping, both will define the morphing profile (in this case, we use the term "3D morphing").

![morph](images/morph.png)



### Using the OM maquettes to create event sequences

Several tools are available to define a sequence of events in the OpenMusic _maquettes_ editors, by creating TemporalBoxes representing the CH-FOF and CH-F0 events. 
This way, basic events such as constant f0, f0 with vibrato/jitter, fofs, fof morphing, etc. can be created and moved within a maquette, to produce complex processes such as a vocal phrase.

![maq1](images/maquetteall.png)
![maq2](images/maq-morph.png)

The maquette containing Chant eventcan be generated from other musical structures, such as OpenMusic's CHORD-SEQ.

![maq-cseq](images/make-maq.png)

-------------------

***Find these different examples (and more) in the OM-Chant library example patches...***


