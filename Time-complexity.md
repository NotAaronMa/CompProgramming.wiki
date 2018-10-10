First, the definition

Time complexity: a functions which states how quickly the time required for a program to execute grows 
***
**for instance:** 

Program a runs in o(n^2)

Program b runs in o(n)

When n is small ex n = 10

a will run in 100 operations

b will run in 10 operations

This may seem like a large difference but computers are so fast that numbers this small will run pretty much instantly

However when the case size is large ex n = 1,000,000 

a will run in 1 000 000 ^2 = 1,000,000,000,000 operations

b will run in 1 000 000 = 1,000,000 operations

A modern computer can do about 10^9 operations per seconds therefore b will run in less than a second however a will run in 1000 seconds or about 16 minutes

The point is that **the operations required for program b to finish grows far faster than program a as the case size grows**
***
this concept is integral to competitive programming because time complexity is very often the difference between a passing and failing solution




