### [My code](../blob/master/EditDistance.cpp)  
### [Problem description and testing server](https://practice.geeksforgeeks.org/problems/edit-distance/0)
### Description of solution  
* _EditDistance( s1[0..i] , s2[0..j] ) >= EditDistance( s1[0..i-1], s2[0..j-1] )_ (obvious by retroactive move), in particular if s1[i]==s2[j] we have equality.  
    
* Otherwise we consider all the three possible edit moves and take the best one.  

**Time cost:** O(|s1||s2|)  
**Space cost:** O(min(|s1|,|s2|))+O(1) additional space   