Welcome to the acm-icpc-2016-regional-tehran wiki!
## Problem A
In this problem you Have to calculate the total fair for each income with the folowing ruuls:
assum x is in come:
1. if x <= 100000 then fair is: x
2. if 100000< x <= 500000 then fair is: x - 0.1*x
3. if x > 500000 then fair is: x - x*0.2
## Problem B
In This problem you Have to cheack to see wheter a sequence maches with the primery sequence or not with the following maching rull:
assum A and B be the primary and the secondary sequences.
for each A[i] and B[i] if A[i]>=B[i] two sequences are mached and they're not otherwise.
### You can do brute-force!
## Problem C
Problem is about a kind of sorting with difderent priorities. We have some voters and firstly each voter can chooses at most three logos and the first one gives 3 point and second one gives two points and the last one gives one point.
 finally you have to predict the winner or winners with the folowing rulls:
1. The Logo with to highest total votes is the winner.
2. in case of tie the logo with the highest first votes number is the winner.
3. in the case of tie again the logo with the highesat second votes number is the winner.
4. and if still haveing tie you have to print all winner logos ID in increasing order...
## Problem D
Here you are given some permutation of numbers from 1 to n and you have to generate a permutation of that numbers that has a condition:
In your permutation if number A comes before number B then at least in half of the permutations A has to become before B.
if we want to take a number before other one we have to see if that is possible or not!

Our solution is to make a priority graph for the numbers and do some thing like topological sorting for that graph.
In that graph nodes are numbers 1, 2, 3, ..., n and edge(u,v) exists if there existes n/2 given permutations that in all of them number u becomes before v.
after creating that graph we can sort the nodes by thir inner degree and pick the greatest one and place it in the answer stack and decrease inner degree of other nodes that has an income edge from that node(node that we picked it up)
and sort nodes again and do it till the last node.
if greatest inner degree is less than n-i then we can say there is no solution for that graph!(why?)

Finally we can print the answer by picking them from the top of stack and, to satisfy this situation that says "If there exists more than one solutions print that one is lexicographically smaller!"
add to sorting conditions, this condition too:

If inner dgree of nodes "a" and "b" is equal them compair number "a" and number "b".

## Problem E
## Problem F
## Problem G
## Problem H
## Problem I
## Priblem J
## Problem K
## Problem L
  