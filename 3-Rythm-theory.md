Minotor is designed to produce synchronized animations. To do this we use midi clock information that can be sent by a sequencer or a mixing software. If you need more information about midi protocol please have a look to http://www.midi.org.

Midi clock contains only tempo information (BPM). This means that we don't realy know when the kicks and snares are played but in most cases we can deduce them. Midi clock sends 24 ticks per quarter note. Most music styles have one beat per quarter note, this means that we can consider that on basic rythm, the kick will take place at tick 0, then we will receive 23 ticks before playing a new kick.

We use that logic with Minotor. For example to produce a flash on each kick of the song we will generate the flash every 24 ticks. We can then ajust the frequency to fit our needs, for example double it.

To know where the tick 0 is, Minotor uses midi start information. We consider that the start information correspond to the first beat. You can also use the “beat reset button” to manually ajust where this kick is without stopping and starting the sequencer.

FIXME : We will add a video example soon to better explain this concept.