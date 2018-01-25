### [My code](../blob/master/TreeandQueries.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/375/problem/D)
### Description of solution  
This problem shew me how careful I ought to be while reading the description of the problem. Not much to say apart from the Mo's strategy: the rest was already known. The new thing for me (since I'm new to algorithms) was the construction of a tree from its undirected graph. Adding to that, I'll need more time to be able to write down quickly such a mix of algorithms without errors.  
**Tim** 187ms     
**Space cost:** O(n+q)  
***
### Time Cost Analysis  
* Input edges, build respective adjacent list undirected graph **O(n)**   
* Dissect the rooted tree from the undirected graph with a BFS erasing all the edges leading to an already visited node **O(n)**   
* Remap colors to the minimum needed integers range for future use; we can save the maximally repeating color for optimization on queries with null answer      
* Linearization of the tree by a DFS (any one), so that for each vertex there is a corresponding pair of indices pointing to the first and last element which belong to the respective subtree in the linearization; in this step it would be possible to save the maximum repeating color for each subtree to avoid supplementary all 0 answer queries (didn't do this in my code ) **O(n)**   
* Input queries **O(q)**  
* Sort queries by number of repetition requested **O(q log q)**   
* Put apart the null queries, remaining with q' active queries  **O(log q)**   
* Apply Mo's algorithms to the extremes associated to the vertex of each query, after having rejected all the null queries  **O(q' log q' )**  
* We will need a vector in the range from 1 to the maximum number of occurrences of any color; what we are going to keep during the scan of vertices from one subtree to another is this vector containing at position i the number of colors repeating at least i times. This is kept updated with the only nice piece of code:
```C++
    for( auto x = order.begin(); x != lastQuery; x++ ){
      while( rf < tree[(*x)->v].pref )
       ++tcolorsbyFreq[ ++tcolorFreq[ *(rf++) ] ];
      while( ri > tree[(*x)->v].prei )
       ++tcolorsbyFreq[ ++tcolorFreq[ *(--ri) ] ];
      while( rf > tree[(*x)->v].pref )
       --tcolorsbyFreq[ tcolorFreq[ *(--rf) ]-- ];
      while( ri < tree[(*x)->v].prei )
       --tcolorsbyFreq[ tcolorFreq[ *(ri++) ]-- ];
   (*x)->sol = tcolorsbyFreq[ (*x)->k ];
```
  The time cost of this last step is **O(q' * sqrt(n))**  


P.S. At the beginning of my C++ training, I strived to always use iterators or range for; but it seems to me that the results are often confusing, apart from trivial scans and some particular cases as the one above.
