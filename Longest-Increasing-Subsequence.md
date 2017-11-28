### [My code](../blob/master/LISnaive.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/longest-increasing-subsequence/0)
### Description of solution  
The naive solution requires consist in checking for increasing elements of the sequence if they are greater of some preceding element which is the endpoint of some not shorter increasing subsequence.  
**Time cost:** O(n^2)  
**Space cost:** O(n)  

Otherwise we could note that of all the LISs of a given prefix of a given length, the one with minimum ending number is always chainable if some other is. This gives this very simple [code](../blob/master/lisNLOGNsimplest.cpp).
**Time cost:** O(n log n)  
**Space cost:** O(|LIS|)   