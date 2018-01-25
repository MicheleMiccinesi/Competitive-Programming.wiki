### [My code](../blob/master/PashmakParmida.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/459/D)
### Description of solution  
Stable sort elements so as to associate to each variable the number of times it has already appeared, both from right and from left. At this point we forget about the original values. Now sort again (not stably) the two vectors; at this point build progressively a BIT: at each step k the BIT should count in position _i_ the elements that are appearing for at most the _k_ th time form right, so that for each element that is appearing for the _k+1_ th time reading from right we sum the value associated to its position in BIT.
Summing all these contributions, we are done.   
**Time cost:** O(n log n)  
**Space cost:** O(n)  

Update: I tried to [reverse the array](../blob/master/PashmakParmidaRev.cpp), so that you just add a sigle entry, but I lost something about 10/20 ms in performace so...
***   
### New Solution (with Segment Tree)  
### [Code](../blob/master/PashmakParmidaSegTree.cpp)  
This is the _fastest_ and _best coded_ by now; I would be curious to try even with a right Fenwick tree, to compare the two data structures...