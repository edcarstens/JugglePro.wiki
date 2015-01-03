Rhythms allow you to specify a musical or percussive rhythm for the sequence of throws to follow. A simple rhythm is implemented by a list of positive integers which are multiples of a specified base period and an integer number of iterations so that it can be repeated if desired. To indicate an infinite number of iterations, use -1.

To enable more complicated compositions, a rhythm can be composed of other rhythms as well as positive integers. So each element of the list in a rhythm can either be a positive integer or a reference to another rhythm object.
