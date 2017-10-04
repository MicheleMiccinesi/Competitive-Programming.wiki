### [My code](../blob/master/CFindPair.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/160/C?locale=en)
### Description of solution  
For an input of all different numbers, after sorting the input vector, the result would be just _(n/(k-1),n%(k-1))_. Here we have also equal numbers, so you should consider that if a number _h_ is repeating _F_ times, we'll have something like _(h,a)(h,a)...F times...(h,a)(h,b)(h,b)...F times...(h,b)_ etc.. Of course it can well be _a=b_, nothing changes in the formula. Once you see this it's obvious.  
I implemented this on a fixed array of N elements (occupying 800KB), maybe with a vector it's faster. I hoped that it would be put in L1 or L2 cache.  
**Time cost:** O(n log n) dominated by sorting the array  
**Space cost:** Could be O(n), of course with array is O(N)  

Technical point: how to force a variable to be put in Cache?