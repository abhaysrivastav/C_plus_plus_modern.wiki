## Motivation:
* Object creation logic becomes too convolved.
* Constructor is not descriptive
    *Name mandated by name containing type.
    * Can not overload with the same sets of arguments with different names.
* Object creation can be outsourced to 
    1) A separate Function. **(Factory method)**
    2) That may exist in a separate class. **(Factory)**
    3) You can have a hierarchy of classes with **Abstract Factory**.

 ## Definition:
A separate component responsible solely for the wholesale creation of objects.

Abstract Factory: A factory construct used to construct the object in the hierarchy. 