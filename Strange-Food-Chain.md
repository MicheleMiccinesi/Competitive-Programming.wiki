### [My code](../blob/master/StrangeFoodChain.cpp)  
### [Problem description and testing server](http://www.spoj.com/problems/CHAIN/)
### Description of solution  
DSU solution: when I meet a new animal I make 3 new singleton sets, that is the animal, the predator and the prey (would there be R kind of animals, we should make K "chained" sets); obviously if we meet this new animal with a constraint to another animal we just link it to the right set. If both animals belong already to some set, check that the union of the requested 3 sets keeps valid our invariant: _the set representative of the prey(predator) is the set representative of the prey(predator) of the set representative_.  
**Time cost:** O(C*n+k)  
**Space cost:** O(n)  
p.s. didn't optimize the input at all... actually I _reserved_ 33% memory more than needed.