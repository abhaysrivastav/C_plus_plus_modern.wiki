* When objects are copied C++ must create a new object from an existing object. 
* When is a copy of an object made?
    * passing object by value as a parameter. 
    * returning an object from a function by value. 
    * constructing one object based on another of the same class.

* C++ must have a way of accomplishing this so it provides a compiler defined copy constructor if you don't.  
  
### Use Case- Pass object by-value
`Player hero{"Hero", 100, 20};`

  `void display_player(Player p){`

   `// p is a COPY of hero in this example`

   `// use p`

   `//Destructor for p will be called`

`}`

### Return object by value:

`Player enemy;

Player create_enemy(){

    Player an_enemy{"Enemy1", 1000, 1000};

    return an_enemy; 

}

enemy = create_enemy();
`
* Copies the values of each data member to the new object.
    * default memberwise copy. 

### Best Practices:
* Provide a copy constructor when your class has raw pointer members.
* Provide the copy constructor with a const reference parameter. 
* Use STL Classes as they already provide copy constructor.
* Avoid using raw pointer data members if possible.
 
 ## Declaring the copy constructor

`Type::Type(const Type &source);`

`Player::Player(const Player &source);`

`Account :: Account(const Account &source);`

## Implementing the copy constructor:
`Type::Type(const Type &source){`

    `// Code to initialization list to copy the object`

`}`

`Player::Player(const Player&source) : name{source.name}, health{source.health}, xp{source.xp}{}`

## Default copy constructor

* memberwise copy.
* Each data member is copied from the source object.
* The pointer is copied what it points to.
* Problem: When we release the storage in the destructor, the other object still refers to the released storage. 

* A deep copy copies all fields, and makes copies of dynamically allocated memory pointed to by the fields. To make a deep copy, you must write a copy constructor and overload the assignment operator, otherwise, the copy will point to the original, with disastrous consequences.

If an object has pointers to dynamically allocated memory, and the dynamically allocated memory needs to be copied when the original object is copied, then a deep copy is required.

A class that requires deep copies generally needs:

* A constructor to either make an initial allocation or set the pointer to NULL.
* A destructor to delete the dynamically allocated memory.
* A copy constructor to make a copy of the dynamically allocated memory.
* An overloaded assignment operator to make a copy of the dynamically allocated memory.

## Move Constructor:
* Sometimes when we execute code the compiler creates unnamed temp variable values.

`int total{0};

total = 100 + 200;
`

* 100 + 200 is evaluated and 300 stored in an unnamed temp value.
* 300 is then stored in variable total.
* then temp value is discarded.
* the same happens with objects as well.

### When it is useful?
* Sometimes copy constructor is called many times automatically due to the copy semantics of C++.
* Copy constructor doing deep copy can have a significant performance bottleneck.
* C++11 introduced **move** semantics and the **move constructor**, this moves an object rather than copying it.
* Optional but recommended when you have a raw pointer.
