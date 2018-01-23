### [My code](../blob/master/CircularRMQnaive2.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/52/problem/C)
### Description of solution  
As we were asked.. this is the first implementation of lazy segment tree that came into my mind. Maybe it's slow.  Will I do better?  
**Time cost:** _O(log n)_  per query/update  
**Space cost:** _O(n)_  

***

During the written exam I understood that with a bit by bit implementation the circularity can be achieved simply by correcting the variance in the most important bit (however I've still to think about laziness in such settings) as you go out of the tree, even if this is not faster probably, but nice; a consequence of this is that we don't need to slice the vector to build the segment tree vector... even nicer. Now I love segment trees. 👍 