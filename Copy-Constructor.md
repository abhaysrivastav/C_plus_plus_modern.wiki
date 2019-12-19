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
 
 


