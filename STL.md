## Element of STL

* Containers
    * Collections of objects or primitive types. 
* Algorithms
    * Functions for processing sequence of elements from container. 
* Iterators
    * Generate sequences of element from container.

### Types of containers:
* Sequence containers
* Associative containers
* Container adapters

### Types of iterators:
* Input iterator
* Output iterator
* Forward Iterator
* Bi-Directional Iterator
* Random Access Iterator

Containers-Common

| Functions  | Description |
| ------------- | ------------- |
| Default Constructor  | Initializes an empty container  |
| Overloaded Constructor  | Initializes with many containers |
| Copy Constructor  | Initializes a container as a copy of another container  |
| Move Constructor  | Move the existing container to new container|
| Destructor  | Destroy a container|
| Copy Assignment (operator =)  | copy one container to another|
| Move Assignment (operator =) | move one container to another|
| size  | Return the number of elements in the container |
| empty  | Return boolean|
| insert | Insert an element into the container|
| operator< operator<= | Return boolean-compare contents of 2 containers|
| operator> operator>=  |Return boolean-compare contents of 2 containers|
| operator== operator!=| Return boolean-contents of 2 containers are equal or not|