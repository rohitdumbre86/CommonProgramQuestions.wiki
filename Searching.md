# Binary Search


## Recursive

 ```
 binarySearchRecursive(A, low, high, key)

   if high < low
    return -1;
   
   mid -> low + (high-low)/2
   
   if A[mid] == key
     return mid;
   else if A[mid] < key
     return binarySearchRecursive(A, mid+1, high, key)

   return binarySearchRecursive(A, low, mid-1, key)

```

## Iterative

```
binSearchIterative (A, key)

  low = 0;
  high = A.length-1;
  index = -1;  
  
  while (low <= high):
  
   mid = low + (high-low)/2;
   
   if(A[mid] == key)
      index = mid;
	  break;
   else if(A[mid] < key)
      low = mid + 1;
   else 
      high = mid - 1;
```	 
     
### Print all the triplets that add to sum.

```
    Sort the array.
    for i = 0 -> n-1
      low = i+1
      high = n-1
      x = array[i]
      while low < high
        int value = x + array[low] + array[high]
        if value == 0
             print x,array[low],array[high]
             low++;
             high--;
        else if value > 0
             high--;
        else 
             low++
```
               
     