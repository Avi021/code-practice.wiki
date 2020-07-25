
> Bitwise code snippet

1. If we have a array of numbers & need to find the elements which occurs odd no. of times, and there is only one that kind of number, then how to find.

`1. Create a variable int result =0
 2. create a for loop : for(int i-0; i< array.length; i++)
 3. check exclusive or (^) with result : result ^ = array[i];
 4. return this result , this will give you the value of odd occuring element.
`

> Note : if there are two or more value which is occuring odd no. of times. this will not give correct result.
