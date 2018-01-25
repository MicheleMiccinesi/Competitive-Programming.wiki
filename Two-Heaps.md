### [My code](../blob/master/TwoHeaps.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/353/B?locale=en)
### Description of solution  
I'll describe a greedy strategy leading to a possible solution.  
We have _n_ numbers in each heap; we want to permute the numbers so that in the end we have _m1_ different numbers in one heap and _m2_ in the other so that we maximize _m1*m2_; of course the total number of different numbers _M_ is fixed. So... if a number is not repeating, it will go only in one of the heaps. Suppose a number _a_ (repeating) is only in heap _1_; now we take one of its occurrences and we put it in heap _2_, permuting with an element _b_ which is appearing strictly more in heap _2_ than in heap _1_; if _b_ occurred more than once, we'll have _m2++_ (and _m1_ cannot decrease). So considering only repeating elements we'll get the maximum product when each element is both in _1_ and in _2_, say we have _mR_ of them. What about the remaining nonrepeating elements? Suppose we have _l1_ and _l2_ of them (in heap _1_ and _2_ respectively); we have _m1 = mR+l1_, _m2 = mR+l2_, to maximize _m1*m2_ with _l1+l2_ constant we have to rearrange them equally; we can do it without decreasing _m1_ nor _m2_ by permuting with repeating elements &tc... So we obtain one possible solution if we order the numbers by the number of their occurrences and then we distribute one element to _1_, the next one to _2_ and so on; this is not the only maximizing solution of course, nor is the obtained partition of frequencies unique.  
**Time cost:** O(n log n)  
**Space cost:** O(n+N)  
***
### Linear Solution   
Can we do it in linear time? Yes, [linear time, same space](../blob/master/TwoHeapsLinear.cpp)... It's not a fake linear time, needing sorting by frequency (i.e. by count sort or radix sort); you can also use hash, we don't care about the order. I was trying to achieve a solution almost on the fly, but in the middle of the process I was left with this solution, because the other one could require too much backtracking to be considered almost on the fly      

**Explaination:** for each different number I keep a struct with 3 members: 
* `n` (`unsigned short`): number of occurrences of such number  
* `v` (`boolean`): used during the assignment to a heap to know if it is the first time that such number is assigned    
* `l` (`boolean`): it tells us the last heap to which such number was assigned  
Then I keep 2 boolean counters:  
* `oneReps`: remembering to which heap the last number occurring once was assigned  
* `oddReps`: used only for numbers repeating an odd number of time, but more than once: it is remembering the heap in which we began to put the last first occurrence of an oddly repeating number  


**Behind the scenes**: the logic is to assign each occurrence of a number one time here, the next one there and so on. But we _can't just alternate in this way with both oddly and evenly repeating numbers_, because each time an oddly repeating number is starting in a group, at the end of the process it will have put 1 more element in such group. So divide even/odd. For performance, to avoid unworthy assignment of variables, I considered separately numbers repeating only once. So:      
* We don't care where we begin to put a number which is repeating an even number of times, that's way the first occurrence of an evenly repeating number is always put in the same heap (say heap 1 in my code).  
* the number appearing once are assigned following their own order, using `oneReps`; only the parity of their number is important to decide where to begin to put the other oddly occurring numbers  
* for numbers occurring an odd number of times (>1): the first one is assigned to the other heap with respect to the last heap in which a number repeating once will ever be assigned; this is done using `oddReps`...   


N.B. I use the struct cube to store results because [printing while calculating](../blob/master/TwoHeapsLinearCout.cpp) is much slower (62ms)  