### [My code](../blob/master/NumberofWayssimple.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/466/problem/C)
### Description of solution  
Solution based on prefix sums. I also wrote a [didactic version](../blob/master/NumberofWays.cpp)  
**Time cost:** O(n)  
**Space cost:** O(n)  
P.S. yes it's silly, but I also wrote a  [version](../blob/master/NumberofWaysfast.cpp) using a cyclic array of dimension 2, even if it's completely a waste of time and space. However it performed equally well! I even tried to put all the input operations together, but the time remained the same. And tried everything with an array. So what could I do? In worst case it took 140ms  
_Update_: I couldn't understand how there could be such faster solutions, so I tried to look at the fastest one (in C++14), pasted it and submitted to the judge's server: it was twice slower than the one that I am proposing (265 ms). so what?!