### [My code](../blob/master/IWGBS0110SS.cpp)  
### [Problem description and testing server](http://www.spoj.com/problems/IWGBS/)
### Description of solution  
Inspect the first digit of a number of n digits; it can be:
* 1: then you can have whatever valid number of n-1 digits  
* 0: then you must have 1,so you have  
  01: then whatever valid number of n-2 digits.  

That is: N(n+2) = N(n+1) + N(n), with N(1) = 2 and N(2) = 3... cucu'!  
**Time cost:** O(n^2)    
**Space cost:** O(n) for n>90    
**Edit:** with the correct version I doubled the required time, so 2 minutes to calculate `Fib(1000000)`; specializing the lib for unsigned integers would improve .  
**TODO:** The next improvement is to calculate everything modulo a power of 2, and transforming it back to the decimal base only when the number has to be displayed!
