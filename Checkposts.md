### [My code](../blob/master/CheckpostsEDU.cpp)  
### [Problem description and testing server](http://codeforces.com/contest/427/problem/C)
### Description of solution  
The first code is an educative version of the elegant algorithm to find the Strongly Connected Components; it physically builds the SCCs, instead than calculating everything on the fly... the same for the transpose. That's way it's the educative version, it uses a lot of space and it's not fast (~200ms). Number of ways to have the same total minimum is given by the product of the number of minimas in each SCC.  
**Time cost:** O(V+E)  
**Space cost:** O(V+E)