From: http://pastebin.com/QpX2gu21

=============================
A belt of size 3 stored in an array of size 5

`*` = values that are not exposed/used and thus irrelevant
```
[internal array] => [belt state as exposed by the CircularBuffer abstraction]
 
[A,B,C,*,*] => [A,B,C]
 ^
 StartIndex (length = 3)
 
Move 1:
[A,B,*,*,Z] => [Z,A,B]
         ^
         StartIndex (length = 3)
 
Move 2:
[A,*,*,Y,Z] => [Y,Z,A]
       ^
       StartIndex (length = 3)
```

=============================
A belt of size 5 where the last 2 values are blocked and moved away, leading to a belt of size 3 still stored in the same array of size 5:
 
```
[A,B,C,D,E] => [A,B,C,D,E]
 ^
 StartIndex (length = 5)
 
Remove last 2:
 
[A,B,C,*,*] => [A,B,C]
 ^
 StartIndex (length = 3)
 
OR:
 
[C,D,E,A,B] => [A,B,C,D,E]
       ^
       StartIndex (length = 5)
 
Remove last 2:
 
[C,*,*,A,B] => [A,B,C]
       ^
       StartIndex (length = 3)
```