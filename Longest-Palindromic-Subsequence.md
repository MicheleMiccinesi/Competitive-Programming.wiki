### [My code](../blob/master/LPSn2.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/longest-palindromic-subsequence/0)
### Description of solution  
I propose 2 solutions; the first is the standard tabular one, which is faster.  
The second one is just a LCS reading the string both from left and from right (implicitly keeping track of both even and odd palindromic substrings) ; it is a little slower, also because I'm using std::vector and resize() etc... and has O(n) space cost. ([code1](../blob/master/LPSn.cpp),[code2](../blob/master/LPS2n.cpp))  
**Time cost:** O(nn)  
**Space cost:** O(nn) or O(n)    

N.B. We could also implement a linear space version of the first one of course.  