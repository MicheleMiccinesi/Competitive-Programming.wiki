### [My code](../blob/master/NestedSegments.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/652/D)
### Description of solution  
We are sure that all the vertices of the segments are distinct, so sorting the endpoints (separately for left and right ones) we remap each left vertex to a number in 1...n; looking at the order of the right endpoints with respect to the left ones we can count nested segments as we would count the inversions in a sequence with a BIT: scanning in decreasing left order we use a right BIT, viceversa a left BIT    
**Time cost:** O(n log n)  
**Space cost:** 3n + const  
The commented parts are my first experiments with C++ fast input.