
***

A juggling pattern is a periodic (repeating) sequence of throws. JugglePro provides many Pattern methods that can be used to transform the juggling pattern, including site swapping (swapping throws), translations, rotation, extending the period, multiplexing.

**States**

JugglePro has the capability of calculating a juggling pattern's entry/exit state. Because the pattern is periodic, the entry state is identical to the exit state. Then there is a method that calculates a minimal transition throw sequence needed to go from one state to another state having the same number of balls and rows. For example, this can be used to create a startup sequence for an excited state pattern.

**Routines**

In JugglePro, juggling patterns can be concatenated in a list to form what is called a routine. A Routine is a list of Routine, Pattern, or Throwseq objects. Routines and Patterns are periodic and therefore can repeat. Throwseq objects are not necessarily periodic and therefore do not repeat. A Pattern or a Routine has a member, iter, that can be set to -1, 0, 1, 2, etc. This tells JugglePro the number of iterations through the periodic loop of throws. Zero iterations tells JugglePro to skip the pattern or routine. An iter setting of -1 tells JugglePro to repeat the pattern or routine forever. The Throwseq object has iter constrained to 1.
