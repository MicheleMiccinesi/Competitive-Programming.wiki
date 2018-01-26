### [My code](../blob/master/MinCostPath.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/minimum-cost-path/0)
### Description of solution  
Dijkstra on the matrix (the text of the problem is quite confusing about the positiveness of the entries)  
Note that here I put in the `std::priority_queue` each new distance assignment; I'm popping the old assignment when they climb to the top of the binary heap.  
Otherwise, augmenting the binary heap structure I implemented, we can link the heap to the vector of nodes, so that each swap in the heap (so any variation of the position of the present nodes in the heap) is automatically updated in the struct representing a node with a swap of the corresponding members. This way it would be possible to actually update the distances.  
The graph is sparse, so this doesn't change the time cost analysis, and a binomial heap should be slower.  
Integer-specific heaps would be better, instead.        
**Time cost:** O(N^2 log N)  
**Space cost:** O(N^2)   
**Important** If entries are not positives, but we are ensured that there isn't any negative cycle, we can simply modify the code to work: just delete the update of visited tag `vv` from `1` to `2`... But in this case we can't guarantee the same time cost of the general case, and the worst case could be worse than Bellman-Ford because of the priority_queue (and even worse because we duplicate elements...); I don't know what's the average time complexity... [code](../blob/master/MinCostPathPatched.cpp)  