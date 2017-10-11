### [My code](../blob/master/MaxPathSum.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/maximum-path-sum/1)
### Description of solution  
We find the max path sum where a path travels through a node only once, starts from a leaf and end in a leaf. So it will be the sum of two paths going from a node to two leaves, one in the left child subtree and the other in the right one; that's why it's enough for each node to know the max root-leaf path in the right child-tree and in the left one.   
**Time cost:** O(n)  
**Space cost:** O(h)