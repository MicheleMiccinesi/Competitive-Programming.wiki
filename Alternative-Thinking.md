### [My code](../blob/master/AlternativeThinking.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/603/A)
### Description of solution  
* Suppose in a substring there are both 0's and 1's. Then the length of the LAS (Longest Alternating Subsequences) starting with 0 differ +-1 from the ones starting with 1. When we flip the values, we swap the lengths.  
* If the substring begins with 1, the LAS is starting with 1, because we can append it before the beginning of any subsequence starting with 0. The same for the end of the substring.   
* Since flipping is the inverse of itself, the flipping of a substring S can be seen as two flippings of substrings starting from the endpoints of the given substring to the end.  
* The flipping F from a certain point a[i] to the end is easy to analyze: if a[i]!=a[i-1], by what we have said before, F is decreasing by one the length of LAS, otherwise F is increasing it. 

In particular the length of the LAS can be evaluated on the fly  
**Time cost:** O(n)   
**Space cost:** O(1)