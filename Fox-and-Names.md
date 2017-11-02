### [My code](../blob/master/FoxandNames.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/510/C)
### Description of solution  
Topological sort (with DFS visit endpoints + stack) of the DAG in which an arrow between letter _x1_ and _x2_ is placed when they are the first different letters between two consecutives names in the author list.    
**Time cost:** O(V+E)  
**Space cost:** O(V+E)