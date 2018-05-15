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
     
