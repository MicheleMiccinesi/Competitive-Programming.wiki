### [My code](../blob/master/SubsetSum64.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/subset-sum-problem/0)
### Description of solution  
Variation of knapsack, without counting.    
**Time cost:** O(nS)  (**0.03s**)   
**Space cost:** O(S)  
Side note: could `std::vector<bool>` be _way_ better? Wrong question. Check instead if `std::valarray<bool>` is optimized as it ought to be.