# Heap

# Youtube URL : https://www.youtube.com/watch?v=t0Cq6tVNRBA
Heaps can be used for multiple reasons such as maintaining priority, sorting, heirarchy. There are two types of heap max and min. We would use a min heap. The minimum heap value is at the root. 

Heaps can be represented as arrays simple arrays.

## How to Implement Heap
So let say we have a array

int[] heap = new int[capacity];

Then a heap can be represented such as
Given an index i 
Left Child : 2*i+1
Right Child: 2*i+2
Parent : (i-1)/2

# Add operation
Add element at the end of the array.
Now call heapify up.

# HeapIfy up
if the last index has a parent 
While the value of the parent index < current index.
Then swap the value with parent.

# Delete Operation.
 
 
