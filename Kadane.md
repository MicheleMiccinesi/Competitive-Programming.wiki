### [My code](../blob/master/CKadane.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/kadanes-algorithm/0)
### Description of solution  
This nice algorithm is based on the obvious observation that a negative summand decreases a sum; so let us keep the temporary maximum, in which we register the peak of the sum, and a sum; when the sum becomes negative, any successive addend would improve the sum, but at the same time summing it without the preceding negative sum would give a bigger sum; so when sum<0 we reset sum to 0. 
A detail: we suppose that we take at least one element: no void sums. This makes the algorithm a bit slower, instead than a `if(sum<0).. else` we have `if ... if` because we should check with max also better, but still negative, sum s.  
**Time cost:** O(n)  
**Space cost:** O(1)