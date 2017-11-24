### [My code](../blob/master/MinJumps.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/minimum-number-of-jumps/0)
### Description of solution  
Given the first element jump[0], we know that we can jump everywhere in [0+1, 0+jump[0]]; choose the max of i+jump[i] in such subarray, say in position j; the successive window will be [0+jump[0]+1, j+jump[j]]; repeat until until we reach the end or the subarray isn't moving anymore.  
In particular we don't even need to store the array (in my code I'm storing it because it's faster)

**Time cost:** O(n)  
**Space cost:** O(1)  