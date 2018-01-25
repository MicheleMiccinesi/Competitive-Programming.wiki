### [My code](../blob/master/CTrappingRainWater2.cpp)  
### [Problem description and testing server](http://practice.geeksforgeeks.org/problems/trapping-rain-water/0)
### Description of solution  
Consider that the level of water in a point is determined by the minimum between the max on the left and the max on the right.  
So we need a leader in array and then another one in reverse order to correct the preceding one up to the absolute maximum. The first one can be done while scanning from input the elements, while the other one only after the scanning is completed; this is what I do in the last code I wrote. Considering instead a very fast input, we can let the algorithm go on both from left and from right, and this is what I was doing in the [preceding code](../blob/master/CtrappingWater.cpp), which **algorithmically** was (up to twice) **better** that the last one.   
**Time cost:** O(n)  
**Space cost:** O(n)  
  
It's nice to repeat this with a 2D array of bricks!  

**P.S.** I finally found the name of the guy who stressed me that there was a linear solution ( in the 1D case ): **Ivan Carosi** 👍 