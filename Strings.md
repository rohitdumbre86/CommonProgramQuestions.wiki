
## Permutations

Algorithm

```
 permA(original_string, new_string)
  if original_string is empty 
     print new_string
  
  for i, 0 -> original_string.length
     s1 -> substring till i
     s2 -> substring from i+1 to original_string length
     permA(s1+s2, new_string+char at i)
```
## Combinations