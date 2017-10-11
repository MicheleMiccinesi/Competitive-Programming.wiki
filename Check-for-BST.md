### [My code](../blob/master/isBST.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/check-for-bst/1)
### Description of solution  
Check recursively passing min and max of each subtree.  
**Time cost:** _O(n)_  
**Space cost:** _O(h)_  
  
Letting in_order print the "splatted" tree to a cyclic array of dimension 2 (so you'll check for a[0]>a[1] then a[1]>a[0] etc...) you can reduce the needed space to O(1).