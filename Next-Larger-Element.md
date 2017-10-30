### [My code](../blob/master/NextLarger.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/next-larger-element/0)
### Description of solution  
Push successively each element in a stack, popping all the elements minor than it: note that the elements removed will have as next larger element the element to be pushed. Finally pop the remaining elements in the stack, which do not possess a next larger element.   
**Time cost:** O(n)  
**Space cost:** O(n)