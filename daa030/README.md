# DAA030
## Difficulty: Easy

Insertion Sort

Insertion sort is a decrease and conquer algorithm that is used to sort arrays. 

Insertion sort works as follows:

Let the array have two parts, one sorted and the other unsorted. Initially, the sorted part consists of the first element of the array, and the unsorted part consists of all the remainder of the array. 
Now we select the first element of the unsorted part (the second element of the array) and swap it with its predecessors until it is in the right position, i.e., its predecessor is smaller than the element. 
Since we have now decreased the size of the unsorted portion, if we apply the same operations repeatedly, we will eventually have a sorted array.
Task 

Insertion sort is partially implemented in the IDE; read the code, complete it and submit to solve the problem. 

Sample 1:
Input
Output
4
3 2 1 4
1 2 3 4