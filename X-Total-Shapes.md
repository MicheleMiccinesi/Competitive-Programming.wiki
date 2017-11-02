### [My code](../blob/master/TotalXShapes1.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/x-total-shapes/0)
### Description of solution  
First solution: DFS without actually creating any additional structure; useful if you want to check in O(1) which shapes two Xs belong to. But in worst case, each _O_ element is checked 5 times!   
**Time cost:** O(N M)  
**Space cost:** O(N M)