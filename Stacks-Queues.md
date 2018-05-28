# Stack

## Array Implementation

    * Create an array.
    * Initialize a TOS(Top of stack) variable to be -1
    
    * Push to a stack operation.
     * Check if TOS is not equal to length of array -1.
     * Pre-increment TOS and save the value to array.
    
    *  Pop to a stack operation
     * Check if TOS is not -1.
     * Save the value from array and Post-decrement TOS.

## Implement Stack using Queue

    Create a stack class with an inline variable.
      Queue<T> queue = new LinkedList<>();
      
    push(T value)
     add element to queue.
     while size > 1 
       deQueue from queue and enQueue to same queue.
     
    T pop()
     queue.remove()
     
    T top()
     queue.peek()

# Queue

## Array Implementation

The array implementation is messy so we shall using linked list implementation.

## Linked List Implementation

    create a class Queue and an internal class called Node
    create two instance variables first and last.
    class Node {
      T ele;
      Node next;
     
    }
    
    enQueue 
       Node current = last;
       last =  new Node(val);
    		 
       if(++total == 0) first = last;
       else current.next = last;
       
    deQueue
       if(total < 0) {
    	throw new Exception(" The Queue is not empty");
    	}
    	  
       T ele = (T) first.value;
       first = first.next;
    		 
        --total;
    	  
       return (T) ele;


## Implement Queue using Stack

Queue can be implemented using two stacks. You can either make enQueue costly or DeQueuing costly.
Making De-Queueing costly is effective coz making enQueuing costly because of empty the stack twice.

See generic algorithm 

    enQueue(q,  x)
      1) Push x to stack1 (assuming size of stacks is unlimited).
    
    deQueue(q)
      1) If both stacks are empty then error.
      2) If stack2 is empty
           While stack1 is not empty, push everything from stack1 to stack2.
      3) Pop the element from stack2 and return it.


## Popular Programming Questions solved using stacks.

* Remove K Digits (Leetcode question)
