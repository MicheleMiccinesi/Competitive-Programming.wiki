### [My code](../blob/master/LISnaive.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/longest-increasing-subsequence/0)
### Description of solution  
The naive solution requires consist in checking for increasing elements of the sequence if they are greater of some preceding element which is the endpoint of some not shorter increasing subsequence.  
**Time cost:** O(n^2)  
**Space cost:** O(n)  

Otherwise we could note that of all the LISs of a given prefix of a given length, the one with minimum ending number is always chainable if some other is. This gives this very simple [code](../blob/master/lisNLOGNsimplest.cpp).  
**Time cost:** O(n log n)  
**Space cost:** O(|LIS|)   

**Variation:** Max Sum Increasing Subsequence ([code](../blob/master/more/MaxSumIncreasingSubsequence.cpp))  
Analogously to the preceding solution, if we look for the max sum increasing subsequence instead than the longest one, we can achieve a O(n log n) solution using a balanced binary search tree to store the optimal maxsum subsequences. In practice we just preserve the condition `if sum(i)>sum(j) then lastEl(i)>lastEl(j)` where i, j are just symbols for the subsequences.  

