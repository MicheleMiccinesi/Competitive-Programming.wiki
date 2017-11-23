### [My code](../blob/master/LCSg4g.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/longest-common-subsequence/0)
### Description of solution  
Given two strings _a_ and _b_, consider as subproblems the prefixes _a[0.i]_ and _b[0.j]_, terminating resp. at the ith and jth letter. We have then:  
* if a[i] == b[j] , LCS(a[0.i], b[0.j]) = LCS(a[0.i-1], b[0.j-1])+1  
* else LCS(a[0.i], b[0.j]) = max(LCS(a[0.i-1], b[0.j]) , LCS(a[0.i], b[0.j-1]) )    

The first version is following closely this recursion; with a bottom-top approach we reduce extra-space.  
**Time cost:** O(|a||b|)  
**Space cost:** O(|a||b|) in top-bottom, O(min(|a|,|b|)+|a|+|b|+cost) in bottom-top approach   


**Variants**  
* Find explicitly one of the LCSs ([code](../blob/master/LCSprint.cpp)):  
for each "flood" of counting numbers in the table, look for a left-up corner, take the letter in it, and cross it   
* Enumerate all the LCSs with repetitions ([code](../blob/master/LCSenurep.cpp)):  
when two different subLCS with the same length meet together there is a right-down corner    
* Enumerate all the LCSs without repetitions:  
maybe I got it with a mix of DP and greedy, I mean: when choosing a letter in a "flood", it should be ONLY the first ONE (or whatever position, but only ONE)...  
* LCS of n strings  