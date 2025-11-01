##### Segment Tree

###### 

###### 

###### When to use?



To answer range queries efficiently.



For example: answer q queries performed on an array of length n. Queries can involve multiple operations like update the array and find sum of subarrays.



arr = \[1,2,-3,5,9,0,4]



Query1: Sum \[0..3]

Query2: Sum\[4..6]

Query3: Update value at index 2 to 10

Query4: Sum\[0..5]



###### 

###### Concept



This is a tree data structure where leaf nodes are the array elements.





 		                        Sum: 18

 		                        Ind: 0..6





 	        Sum: 5                                         Sum: 13

 	        Ind: 0..3                                      Ind: 4..6





   Sum: 3	          Sum: 2		     Sum: 3	             Sum: 4

   Ind: 0..1	          Ind: 2..3                  Ind: 4..5               Ind: 6





Sum: 1	 Sum: 2     Sum: -3	 Sum: 5       Sum: 9	   Sum: 0

Ind: 0   Ind: 1     Ind: 2       Ind: 3       Ind: 4       Ind: 5







