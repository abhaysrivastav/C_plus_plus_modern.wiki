## Using const with classes:
* Pass arguments to class member methods as const.
* We can also create the const object.

### Creating the const object:
* villain is a const object so its attributes can not be changed.

 ` const Player villain{'Villain', 100, 55};`

### What happens when we call member methods on a const object.
`const Player villain{'Villain', 100, 55};`

`void display_player_name(const Playet &p){`

   `cout << p.get_name() << endl;`

`}`

` diplay_player_name(villain);` **// Error**

## Static class members 
* class data members can be declared as static.
    * A single data member that belongs to class, not the objects. 
    * Useful to store class-wide information. 

* Class function can be declared as static.
    * Independent of any object. 
    * Can be called using the class name.