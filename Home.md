Welcome to the JugglePro wiki!

**What is JugglePro?**

***

JugglePro is a [juggling pattern](Pattern) viewer based on an extended multi-hand notation called [MHN+](MHN). It it built with [Pixi.js](http://www.pixijs.com/), a fast graphics library written in [Javascript](w3schools.com). The viewer allows you to view a 3D pattern from different angles (projected onto your 2D screen), but not 3D in the sense of needing 3D glasses. Hand movements are implemented with a hand movement function that is passed into a Hand object when it is constructed. There is a small but growing library of hand movement functions in the Handfun class. I employed robot kinematics to simulate the upper arm, forearm, and hand. It doesn't support finger movements but it does a nice job of connecting a sequence of poses while avoiding jerky movements.
