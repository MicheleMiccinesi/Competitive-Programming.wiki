### [My code](../blob/master/Chatroom.cpp)  
### [Problem description and testing server](http://codeforces.com/problemset/problem/58/A)
### Description of solution  
Scan the string "hello" together with the input string, advancing the iterator in "hello" only when the right letter is found in the input string.  
**Time cost:** O(wordLenght)  
**Space cost:** O(hello) I use O(wordLenght+hello) because getting all the input together is faster