### [My code](../blob/master/CLargestEvenNumber.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/largest-even-number/0)
### Description of solution  
**Time cost:** O(N)  N number of digits  
**Space cost:** O(1)  
I don't check for minimum of odd numbers because this means an extra check for each odd digit, so potentially O(n), while just cout'ing  everything in order means just a O(1) wasted time.