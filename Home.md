C#


Bil bil = new Bil(); //
Declaration: It declares a variable named bil of type Bil.
Initialization: It creates a new instance (or object) of the Bil class and assigns it to the bil variable.
//

Public Method Pris(): This is a method that returns a decimal value. The decimal returned is 100.000M;

//

Public Property Aargang: The class has a public property named Aargang. It allows controlled access to the private field _aargang through its get and set accessors.

The get accessor returns the value of _aargang.

The set accessor assigns a value to _aargang. This structure allows other parts of the code to read and write this field in a controlled manner.

//

Private Field _aargang: The class contains a private integer field called _aargang. This field is not directly accessible from outside the class, ensuring encapsulation.

Create Bil Object: The line Bil bil = new Bil(); creates a new instance of the Bil class and assigns it to a variable named bil.

Call Pris Method: The line bil.Pris(); calls the Pris method on the newly created Bil object. It is expected to return a decimal value. 