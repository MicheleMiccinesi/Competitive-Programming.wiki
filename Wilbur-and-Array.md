### [My code](../blob/master/WilburArray.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/596/B)
### Description of solution  
Imagine the array as a bar-graph : [0,n] -> Z . Imagine we have to build it with wood sticks, and we pay only for vertical sticks; we don't care about what happens after n.     
* Each move is adding at most 1 vertical stick, so counting the vertical sticks is a lower bounds to the needed moves.  
* Beginning from the leftmost element, just add the sticks needed to arrive to the next one with an equal number of moves  

... In particular needed sticks are evaluated on the fly.  
**Time cost:** O(n)   
**Space cost:** O(1)