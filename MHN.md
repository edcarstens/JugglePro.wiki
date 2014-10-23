***
**MHN (Multi-hand Notation)**

Before MHN+ there was MHN, a 2D matrix of hand/throw pairs. Each row of the matrix is a list of
throws that a particular hand is to make in the juggling pattern. A column
corresponds to a time at which throws occur. The hand/throw pair tells the
hand the ball's destination for the throw. It specifies the destination hand, which
could even be the same hand, and the destination time (obviously a future
time). It is up to the person controlling the hand to make the proper throw
to make this happen. Accurate throws are crucial to successful juggling!

***

**MHN+ (Extended Multi-hand Notation)**

MHN+ is a 3D matrix of hand/throw pairs. Instead of allowing only one ball
to be thrown at a time from a hand, multiple balls are allowed. This adds
a third dimension to the matrix called multiplex slot. For example, suppose
you are holding two balls in one hand. Then the MHN+ matrix would be

`[[[ [0,1], [0,1] ]]]`

We are equating row0 with your hand here. If you hold two balls in each hand,
another row (row1) may be used to represent the other hand:

`[[[ [0,1], [0,1] ]],`

 `[[ [1,1], [1,1] ]]]`

Now suppose you juggle all four balls in a synchronized fountain.

`[[[ [0,2], [0,0] ]],`

 `[[ [1,2], [1,0] ]]]`

The hand/throw pairs with 0 throw-height can be discarded now. That makes
sense because this is no longer a multiplex pattern, so there should be no
need for multiplex slots.

`[[[ [0,2] ]],`

 `[[ [1,2] ]]]`

So far each hand is juggling two balls and always throwing to itself. Let's
swap the throws so that your right hand throws to your left, and your left
to your right.

`[[[ [1,2] ]],`

`[[ [0,2] ]]]`

***

**Simplified MHN+**

The previous pattern can be simplified by replacing row numbers with letters (A,B,C,..).
This is more readable for us humans, but not so much for computers. JugglePro uses
integers for rows, but may convert rows to letters when showing MHN+ to us humans.

`[[[ B2 ]],`

`[[ A2 ]]]`

***

**Phases, Rows, and Hands**

So what if you juggle four balls in an asynchronous fountain? In this pattern,
your hands never throw at the same time, they alternate throws. How is this
going to be notated? We could insert those ugly zero-throw-height pairs if
forced to represent each hand with a row. But this is not only ugly, it is
wasteful. We are all for simplification here. So what if the pattern consists
of just one row and this row now corresponds to both hands. The two hands
share the row (alternating each column) and agree on which hand goes first.
Naturally, the destination hand becomes a function of time as well as
the row, so it is a bit harder to figure out how to make each throw.
But look how simple our pattern becomes now!

`[[[ [0,4] ]]]   (with 2 phases)`

Yes, we changed the 2's to a single 4. It would be very hard to juggle this
pattern with only one hand. Thankfully, God gave us two.
This is a simple example of a multi-phase pattern, in this case there are
two phases, one for each hand. But if you juggle with someone else, the two
of you now have a total of four hands and could have four phases.  Or, if
you like you can have three phases. You just have to agree on an order and
then figure out where each throw must go to execute the pattern.
Oh, the possibilities!
