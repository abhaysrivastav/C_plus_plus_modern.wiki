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

## Iterators
* Allows abstracting an arbitrary container as a sequence of the element.
* They are objects that work like pointers by design.
* Most container classes can be traversed with an iterator. 

* Iterator must be declared based on the container type they will iterate over. 

` conatiner_type::iterator iterator_name`

`vector<int>::iterator it1;`

`list<string>::iterator it2;`

`map<string, string>::iterator it3;`

`set<char>::iterator it4;`

### Using iterators:

`std::vector<int> vec{1, 2, 3};`

`vec<int>::iterator it = vec.begin();`

`while(it!=vec.end()){`

    `std::cout << *it << endl;`

    `++it;`

`}`

