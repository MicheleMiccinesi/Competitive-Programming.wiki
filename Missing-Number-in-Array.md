### [My code](../blob/master/CMissingNumberArray.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/missing-number-in-array/0)
### Description of solution
Since _^_ (_XOR_) is associative and commutative, the fact that _X^X = 0_ means that the inverse of _^_ is _^_ itself. So if we precalculate in a variable _x_ the result of _1^2^...^n_, where _x_ needs _[log n] + 1_ bits, then the missing number is given by _^_-ing _x_ successively with the given _n-1_ array elements. Not considering the precalculation, we have then, for each test case:  
**Time cost**: _n-1 XOR_ operations  
**Space cost**: _[log n]+1_ bits (adding to 2 _[log n]+1_s for input of _n_ and of array elements, which are read in a single variable)  

In theory we would have other _n XOR_ operations; but we can save on them by giving a meaning to _1^2^...^n_:  
suppose _n_ has _k_ bits; how many times in the numbers _<= n_ the bit at _j_-th position (_1<=j<=k_) is 1?  
Answer: _2^(j-1)[n/2^j] + [(n%2^j)/2^(j-1)] (n%2^(j+1)+1)  ==_  
_(n >>= j) <<= (j-1) + (n & (1 <<= j-1))(1 + n&( (~0) <<= j-1))_  
Of course we need this _%2_, so denoting by _n[j]_ the bit _j_ of _n_,  
_(1^2^...^n)[1] = n[1]^n[2]_  
_(1^2^...^n)[j] = n[j]&~n[1]_  
that is, we switch between _4_ cases, looking at the littlest _2_ bits of _n_:  
_**00** (n%4 = 0): (1^..^n)=n_   
_**01** (n%4 = 1): (1^..^n)=1_  
_**10** (n%4 = 2): (1^..^n)=n+1_  
_**11** (n%4 = 3): (1^..^n)=0_  
  
Is this analysis needed? Of course not, just take the first _4_ cases, then it is straightforward by induction, since while XORing increasing numbers, in every appropriate cycle of _4_, every bit except the first (littlest) _2_ do not change! And can be generalized to various XOR sums
  
If you know techniques to write faster code let me know, please!
