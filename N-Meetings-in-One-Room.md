### [My code](../blob/master/NMeetingsInARoom.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/n-meetings-in-one-room/0)
### Description of solution  
Sort by increasing finishing time of the meetings, take successively the first one that fits. The proof is encapsulated in the preceding proposition.    
**Time cost:** O(N log N)  
**Space cost:** O(3N)  