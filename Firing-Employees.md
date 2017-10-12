### [My code](../blob/master/FiringEmployee.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/firing-employees/0)
### Description of solution  
Two subproblems:  
1) Employees have a tree like hierarchy, with Alfred on top; but we don't need to put in memory the tree, it's sufficient to calculate recursively how many seniors each one has on top, and since we can't do this on the fly,for this part we have  
**Time cost:** O(n)   
**Space cost:** O(n)  
  
2) Primality testing: ... it really depends on the test cases (how many and with how big the n's) which solution is the better. However we have a limit of _10^5_ employees, so we'll have to check primality up to _2*10^5_; there are less than _18000_ primes in such interval; it seems that we have also limits on source code dimensions, so if we want to keep all of them we have to calculate them on the fly. This is the first solution I [implemented](../blob/master/MyFirstSieve.cpp) (because in any case I would need to calculate the first primes...), but it is slow, it's not meant to be tested. So this would be (for primality testing only) in case we could save the bool vector _v[i] = I is prime_  
**Time cost:** O(1)  
**Space cost:** O(n)  
Since we can't save the bool vector we could just save the _<18000_ ordered primes, we would have:  
**Time cost:** O(log ( n ))  (**this is not true** because we can use the right interpolation search using the prime number theorem!... and with Riemann Hypothesis we would go further)  
**Space cost:** O(n/log n)  
Or we could use even less space for primality testing, so we can prepalculate what is needed meeting the restrictions on source code lenght: save the primes less than _sqrt(2*n)_, then for each number check _mod_ those primes:  
**Time cost:** O(sqrt(n)/log n)  
**Space cost:** O(sqrt(n)/log n)  
The last one is the solution that I chose to send. The primes are generated with the other source code. Considering the overall complexity of primality testing for n numbers + the sieves to find the primes, we have for time cost   
O(n)+O(n log log n) = O(n log log n)  **Vs**  O(n log n)  **Vs**  O(n^(3/2)/log n)  