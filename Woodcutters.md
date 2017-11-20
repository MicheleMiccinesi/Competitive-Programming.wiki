### [My code](../blob/master/WoodcuttersG.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/545/problem/C?locale=en)
### Description of solution  
Greedy Step: beginning from left, if possible cut the tree to the left of its roots, this won't preclude any possibility in the subsequent moves. If not possible, cutting it to the right could preclude at most 1 cut tree to the right of it, which is the same that we are gaining, so no loss.  

In particular can be evaluated on the fly  
**Time cost:** O(n)   
**Space cost:** O(1)