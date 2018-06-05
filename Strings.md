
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


## Pattern Matching KMP

The pattern matching algorithm first analyzes the pattern itself by analyzing the pattern itself. It creates a prefix table. Using this prefix table we determine while pattern matching how many skips can be made while matching. 

**Prefix Table**
 
The basic concept of prefix table is to calculate the common and largest of prefix and suffix of string at that point.
So example the string "ABABA" 
* Prefixes at character "A" is "A", "AB", "ABA", "ABAB"
* Suffixes at character "A" is "A", "BA", "ABA", "BABA"
So the longest common string is "ABA" i.e. length is 3 so we store 3



