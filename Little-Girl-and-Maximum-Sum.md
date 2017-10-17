### [My code](../blob/master/LittleGirlMaxSum.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/276/C?locale=en)
### Description of solution  
Sort the given elements; to see how many times a given index is selected with the choosen queries, prefix-sum the queries! Then sort them and multiply the most hit index with the greatest element to maximize the sum.  
**Time cost:** O(n log n)  
**Space cost:** O(n)