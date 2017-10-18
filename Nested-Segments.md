### [My code](../blob/master/NestedSegments.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/652/D)
### Description of solution  
We are sure that all the vertices of the segments are distinct, so sorting the endpoints (separately for left and right) we remap each left vertex to a number in 1...n; looking at the order of the right endpoints with respect to the leftones we see that this is like counting the inversions with a BIT
**Time cost:** O(n log n)  
**Space cost:** 3n + const  
P.S. Since input data is quite big I was looking for a "real C++" fast input, that's why in the source code there are commented parts... I was trying to read chunks of input per time, but it's not working by now on the judging servers...