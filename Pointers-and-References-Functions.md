## Potential Pointer Pitfalls

*  Uninitialized pointers

    `int *int_ptr;`

    `...`

    `*int_ptr = 100; //  Hopefully a crash`

*  Dangling Pointers
    * Pointer pointing to released memory. 
       * For example 2 pointers point to the same memory.
       * 1 pointer releases the data with delete.
       * The Other pointer accesses the release data. 
   * Pointer that points to memory that is invalid. 
       * This is when we return a pointer to a function local variable. 
*  Not checking if new failed to allocate memory.
    * If new fails an exception is thrown.
    * We can use exception handling to catch exceptions. 
    * Dereferencing a null pointer will cause a program to crash. 
* Leaking Memory.
    * Forget to release allocated memory with delete.
    * If we lose pointer to the storage allocated on the heap, there is o way to get that storage again.

**What is Reference?**
* An alias for a variable.
* Must be initialized to a variable when declared.
* Cannot be null. 
* Once initialized can't be made to refer to a different variable.
* Very useful as function Parameter.

### When to use pointers vs reference parameters:
* Pass-by-value:
    * When the function does not modify the actual parameter.
    * The Parameter is small and efficient to copy.
* Pass-by-reference:
    *  When the function does modify the actual parameter.
    * The Parameter is expensive to copy.
    * Its OK to the ptr to point to nullptr.

## Implementing member functions 
* Members methods have access to member attributes.
    * So we don't need to pass them as arguments. 
* Can be implemented inside the class declaration. 
    * Implicitly inline.

* Can be implemented outside the class declaration.
    * Need to use _**Class_name::method_name**_


