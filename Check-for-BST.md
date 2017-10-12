### [My code](../blob/master/isBST.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/check-for-bst/1)
### Description of solution  
Check recursively passing min and max of each subtree.  
**Time cost:** _O(n)_  
**Space cost:** _O(h)_  

#### Better solutions    
Letting in_order print the "splatted" tree to a cyclic array of dimension 2 (so you'll check for a[0]>a[1] then a[1]>a[0] etc...) you can reduce the needed space to O(1) - [code](../blob/master/CheckBSTca.cpp) with redundant structures. Of course instead than a pair of values you can just _store the last seen value_ and then confront it with the next one (**[code](../blob/master/CheckBST.cpp)**). So  
**Time cost:** _O(n)_  
**Space cost:** _O(1)_  
  
So, considering also the problem on [preorder for BST](Preorder-Traversal-and-BST) and the fact that postorder is equivalent to preorder with a mirrored array and definition of comparator <, we have the following space cost for the checks:  
in_order needs O(1) space  
pre_order needs O(h) space  
post_order needs O(n) space.  
Can these be improved?