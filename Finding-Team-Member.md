### [My code](../blob/master/CFindingTeamMember.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/579/B?locale=en)
### Description of solution  
I have many solutions for this one. The first which I am uploading is the worst, but it let me play with operator overloading, and it'll let me see how much lists are slower than vectors/arrays when the elements are small (unless you push front all the time); this is the only reason I am putting it here. Just to say, in the worst test case with 400 pair it took over 1800ms and 10MB of memory... The algorithm is trivial:  
build an element for each couple, containing strenght of the hypothetical couple and a pair of index (of contestants).  
Sort elements by strenght, choose the max, delete all the elements containing one of the already choosen contestants, then repeat.
So we have: _n(2n-1)_ deletions; a sort of _n(2n-1)_ elements; for each delete cycle we have a search on a max of _bin(2n-2k,2)_ elements, so at most _n(n+1)(4n-1)/6_ readings and checkings... And because of this we should have:  
**Time cost:** O(n^3)  
**Space cost:** O(n^2)  
With list we have large constants.. With vectors we have more readings (or more deletions in O(n) time), that is at most _n^2(2n-1)-n(n-1)/2_, so the coefficient of _n^3_ is _2_ instead than _2/3_, so it's just a matter of constants if we don't change strategy.  
So, let's change strategy, and see what happens: well, we'll obtain  
**Time cost:** O(n^2 log n)  
**Space cost:** O(n^2)  
I didn't tell you how.. guess it! :)  It's very similar to merging _n_ sorted arrays  
And then the last, always O(n^2 log n), but faster than the merging of _n_ sorted arrays; instead than deleting, check them in a separate array of participants. Same time cost and space cost of the preceding method? Only in O()..