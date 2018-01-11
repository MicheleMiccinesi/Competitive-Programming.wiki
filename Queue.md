### [My code](../blob/master/QueueLinear.cpp)  _general case_  
### [My code](../bloc/master/QueueLinearStrict.cpp)  _strictly taller, non-unique heights_  
### [Problem description and testing server](http://codeforces.com/problemset/problem/141/C?locale=en)
### Description of solution  
This is a nice linear solution, in time and space.  
I hope the code to be self-explaining.
There is an even easier solution starting from the front of the queue if we accept equal heights and we assume that taller is 'strict', using heights from 1 to the number of different numbers of taller persons registered.    
**Time cost:** O(n)  
**Space cost:** O(n)  


***

#### Old Solution  
#### [My code](../blob/master/Queue.cpp)
If a person sees _k shorter persons_ in front of him, he must be at least in the (k+1)th place of the queue. Sorting persons in increasing order of "shorter persons in front of him" we check this. We can assign possible heights starting from the back of the queue: in fact for him only the heights of people in front of him are a matter of interest. Say person in position j (counting from 0) has height _FreeSlot(k)_, where _FreeSlot(k)_ is the smallest height > k not already taken by others; it is sufficient to prove that we're filling all the height positions 0...k-1 after the person with height _FreeSlot(k)_, which is surely happening if we are assigning each person height _FreeSlot(number of shorter persons in front of him)_, because when we meet a person with a certain k we are sure that no slot < k has already been met.  
For the same problem with taller persons just choose n-height.   
**Time cost:** O(n log n)  
**Space cost:** O(n)