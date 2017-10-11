### [My code](../blob/master/CheckPreorder.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/preorder-traversal-and-bst/0)
### Description of solution  
What's the property of preorder traversal (of a BST!!)?  
node leftchildtree rightchildtree  
So when you find in the sequence a number > node, you can't come back (you are in a right subtree). That's why I decided to save node in a stack (while reading the array): when I push a new element I transfer from the stack all the elements minor than the present one and put them in a variable. This variable is telling us what's the minimum that any next element can have; and clearly by construction the stack is ordered. So clearly  
**Time cost:** O(n)  
**Space cost:** O(h)