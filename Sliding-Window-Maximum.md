### [My code](../blob/master/CmaxSubarrayK.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k/0)
### Description of solution  
While reading the array, we put back the element in a deque letting it pop back all the elements minor to it; before reading the maximum, which will be in the front, we pop front the elements not anymore in the k-window (so we'll need to save both the key and the index for each element), then we read the top element which will be the maximum in the present window  
**Time cost:** O(n)  
**Space cost:** O(k)  
Time cost is evident; let me prove space cost, in particular how long could the deque be at any moment?
It is sufficient to note that from back to front the deque is increasing in keys but decreasing in array index, because if _e1.key>e2.key_ and _e1.index>e2.index_ then _e1_ popped back _e2_ when we put it. So at any moment the deque cannot contain more than _k_ elements, and adding to that the element that we (eventually) pop front can only be the element just exited from the window, not the preceding ones.