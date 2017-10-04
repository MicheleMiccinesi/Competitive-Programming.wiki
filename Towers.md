### [My code](../blob/master/CTowers.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/37/A?locale=en)
### Description of solution  
Since the possible heights of bars are fews and of the same order of the number of bars at our disposal, I just use an array to index the height, and proceed to maintain in a variable the temporary maximum number of bars of a same lenght, plus a counter with the number of different heights (so different towers).  
**Time cost:** O(n) dominated by input  
**Space cost:** O(N)  

Are there faster solutions for such a range of input?  
If we had a huge number of possible heights, I would use instead `map` or some other form of hashing.