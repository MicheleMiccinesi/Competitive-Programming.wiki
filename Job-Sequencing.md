### [My code](../blob/master/JobSequencing.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/job-sequencing-problem/0)
### Description of solution  
The problem can be seen as a dynamic version of the Knapsack Problem without weights, which is trivially greedy; to represent faithfully this idea, I keep a priority queue of the jobs that can be done at a specific time. And alternative solution could be to sort all jobs by profit and then insert them in decreasing order if a "time slot" is available, using path compression or binary search to find a free slot.  
**Time cost:** O(n log n)  
**Space cost:** O(n)  