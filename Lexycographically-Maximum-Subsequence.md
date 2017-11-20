### [My code](../blob/master/LMS.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/196/A?locale=en)
### Description of solution  
Greedy Step: the solution begins with the letter with maximum order.  
Implementations: 
* Input the string; read the string in reverse order, because once a letter with greater order is found only greater or equal letters can be choosen; after input the solution is O(|input|)    
* In put the string; instead than saving the string, create a vector of stack, a stack for each letter, and while reading the string from input push the letter in the appropriate stack. After this, the solution time cost is O(|solution|+|alphabet|).  ([code](../blob/master/LMSstacks.cpp)
  
**Space cost:** O(|input|)