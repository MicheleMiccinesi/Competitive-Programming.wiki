### [My code](../blob/master/TTDSP2.cpp)  
### Problem description
Imagine a relief map; you wanna know how much water could be contained at most in a rectangular subset of the map. The multidimensional version is not a worthless abstraction: just think about fermions in a potential (in phase space or whatever). So the multidimensional problem is really important. So,  
_first task_: given the tensor, efficiently calculate the "capacity"  
_second task_: given random potential, what's the probability distribution of the capacity?  
### Description of solution  
_First task_:  
When we solved the 1 dimensional subproblem, in the most efficient solution we started from the boundary of the array and proceeded filling with the minimum of the "moving boundary".  
This wasn't clear to me when I solved the 1D problem; I understood this while struggling to efficiently solve the multidimensional version.  
**Time cost:** O(d^2 (2n)^d log n)  
**Space cost:** O(n^d)  
_Second task_:  
1D is trivial, E -> 1/2.  
2D is not trivial, we have a smooth increasing distribution toward the center, E something like pi/8?  
3D seems completely different; should be related to the counting of different closed "surface" in 3D; E is less than 0.01  
etc...computer: done. Now it's our business.  
Here the DFS is implemented recursively (and in truth passing "level" is wasted stack space), so here is a version with dynamic allocation (it's a BFS) ([code](../blob/master/TTDSPbfs.cpp)), slower but necessary for long searches.