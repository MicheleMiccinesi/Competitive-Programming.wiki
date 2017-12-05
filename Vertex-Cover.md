### [My code](../blob/master/VertexCover.cpp)  
### [Problem description and testing server](http://www.spoj.com/problems/PT07X/)
### Description of solution  
Build the tree as a undirected graph; give a direction to the tree and calculate min vertex cover (mvc) with a postprocessing visit, given a free choice root. Recurrence relation for mvc ( C(x) is the set of children of x ):  
_mvc(x) = min( i+Sum{c in C(x)}mvc(c), Sum{c in C(x)}(1+Sum{cc in C(c)}mvc(cc)) )_  
To avoid multiple calls save in each node x both _mvc(x)_ and _Sum{c in C(x)}mvc(c)_  
**Time cost:** O(N)  
**Space cost:** O(N)