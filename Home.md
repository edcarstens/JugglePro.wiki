Welcome to the JugglePro wiki!

**What is JugglePro?**

***

JugglePro is a [juggling pattern](Pattern) viewer based on an extended multi-hand notation called [MHN+](MHN). It it built with [Pixi.js](http://www.pixijs.com/), a fast graphics library written in [Javascript](w3schools.com). The viewer allows you to view a 3D pattern from different angles (projected onto your 2D screen), but not 3D in the sense of needing 3D glasses. Hand movements are implemented with a hand movement function that is passed into a Hand object when it is constructed. There is a small but growing library of hand movement functions in the Handfun class. I employed robot kinematics to simulate the upper arm, forearm, and hand. It doesn't support finger movements but it does a nice job of connecting a sequence of poses while avoiding jerky movements.

A juggling pattern is a periodic (repeating) sequence of throws. JugglePro provides many Pattern methods that can be used to transform the juggling pattern, including site swapping (swapping throws), translations, rotation, extending the period, multiplexing. It also has the capability of calculating a juggling pattern's entry/exit state. Because the pattern is periodic, the entry state is identical to the exit state. Then there is a method that calculates a minimal transition throw sequence needed to go from one state to another state having the same number of balls and rows.
