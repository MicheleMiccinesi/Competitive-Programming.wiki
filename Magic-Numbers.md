### [My code](../blob/master/magicNumbers.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/320/A?locale=en)
### Description of solution  
Reading the number from right, if the number is magic we should meet one of the three blocks, and, reading from right, they are disjoint choices. In fact, in this particular case, we could just check that:  
* we have only 1's and 4's  
* we have at most two consecutive 4's  
* the greatest digit is 1  

**Time cost:** O(log n)   
**Space cost:** O(log n)