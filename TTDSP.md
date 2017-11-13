### [My code](../blob/master/TTDSP.cpp)  
### Problem description
Imagine a relief map; you wanna know how much water could be contained at most in a rectangular subset of the map. The multidimensional version is not a worthless abstraction: just think about fermions in a potential (in phase space or whatever). So the multidimensional problem is really important. So,  
_first task_: given the tensor, efficiently calculate the "capacity"  
_second task_: given random potential, what's the probability distribution of the capacity?  
### Description of solution  
_First task_:  
When we solved the 1 dimensional subproblem, in the most efficient solution we started from the boundary of the array and proceeded filling with the minimum of the "moving boundary".  
This wasn't clear to me when I solved the 1D problem; I understood this while struggling to efficiently solve the multidimensional version. I was happy.  
**Time cost:** O(d^2 (2n)^d log n)  
**Space cost:** O(n^d)  