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

### A special stack 
#### Code a special stack with push, pop, getMin, isFull with O(1) time complexity

Solution: Use two stacks: one to store actual stack elements and other as an auxiliary stack to store minimum values. The idea is to do push() and pop() operations in such a way that the top of auxiliary stack is always the minimum. Let us see how push() and pop() operations work.

Push(int x) // inserts an element x to Special Stack 
1) push x to the first stack (the stack with actual elements)
2) compare x with the top element of the second stack (the auxiliary stack). Let the top element be y.
…..a) If x is smaller than y then push x to the auxiliary stack.
…..b) If x is greater than y then push y to the auxiliary stack.

int Pop() // removes an element from Special Stack and return the removed element 
1) pop the top element from the auxiliary stack.
2) pop the top element from the actual stack and return it.

The step 1 is necessary to make sure that the auxiliary stack is also updated for future operations.

int getMin() // returns the minimum element from Special Stack 
1) Return the top element of auxiliary stack.

We can see that all above operations are O(1).
Let us see an example. Let us assume that both stacks are initially empty and 18, 19, 29, 15 and 16 are inserted to the SpecialStack.

Space Optimized Version

The above approach can be optimized. We can limit the number of elements in auxiliary stack. We can push only when the incoming element of main stack is smaller than or equal to top of auxiliary stack. Similarly during pop, if the pop off element equal to top of auxiliary stack, remove the top element of auxiliary stack. Following is modified implementation of push() and pop().

#### Reversing a list

    Algorithm: reverse(head, k)
     * Reverse the first sub-list of size k. While reversing keep track of the next node and previous node. Let the pointer to the next node be next and pointer to the previous node be prev. See this post for reversing a linked list.
     * head->next = reverse(next, k) /* Recursively call for rest of the list and link the two sub-lists */
     * return prev /* prev becomes the new head of the list (see the diagrams of iterative method of this post) */
##### Code
    Node reverse(Node head, int k)
        {
           Node current = head;
           Node next = null;
           Node prev = null;
            
           int count = 0;
     
           /* Reverse first k nodes of linked list */
           while (count < k && current != null) 
           {
               next = current.next;
               current.next = prev;
               prev = current;
               current = next;
               count++;
           }
     
           /* next is now a pointer to (k+1)th node 
              Recursively call for the list starting from current.
              And make rest of the list as next of first node */
           if (next != null) 
              head.next = reverse(next, k);
     
           // prev is now head of input list
           return prev;
        }  