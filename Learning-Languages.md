### [My code](../blob/master/LearningLanguagesAL.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/277/problem/A)
### Description of solution  
First thought: each language is a node, each employee is a node, create links between each employee and the languages he knows; count connected components containing an employee. Think about them as vertices (if you put everything in a single array, just start the DFS or BFS or whatever in the part of the array where you stored the employees nodes). To create a connected graph out of this nodes, if there is a language known in a connected component just use this for the remaining nodes, otherwise teach a new language to an employee of each group.  
**Time cost:** O(E+V)  
**Space cost:** O(E+V)  
Because of the particular configuration it is more space efficient to use a matrix in almost all cases ( [tested code](../blob/master/LearningLanguagesM.cpp) ). Using bits the cost of merging two nodes becomes reduced by a factor of 64   
  
N.B. The solution where ios is synced with the stdio if twice faster for the adjacence list solution, the opposite for the second solution... Trying to understand what's going on ?!  