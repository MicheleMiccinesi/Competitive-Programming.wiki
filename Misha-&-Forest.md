### [My code](../blob/master/MishaForest.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/501/C?locale=en)
### Description of solution  
We have a forest of trees; we are not interested in isolated nodes (d=0); for leaves (d=1) s will be the index. So just go for the leaves :) Then use the fact that XOR is commutative, associative, and the inverse of itself.     
**Time cost:** O(n)  
**Space cost:** O(n)