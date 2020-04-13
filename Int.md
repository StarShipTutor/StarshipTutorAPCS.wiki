## Primitive Data Type - int

* Contains - Signed Integer
* Default - 0
* Size - 32
* Range - -2147483648 to 2147483647

## Wrapper Class - Integer

The wrapper class Integer is used to crate an object out of an int.

There are many useful static and instance methods. Here are a few
```
int a, b;
int radix; // in integer signifying the base, usually 2, 8, 10 or 16

Integer anInteger, anotherInteger;

String aString;

int value = Integer.compare     ( a, b );           // compares two ints a and b
int value = anInteger.compareTo ( anotherInteger ); // compares integer values of two Integers



// There are many methods for converting Integers to Strings and vis versa 

// or Static Méthodes

int theValue   = Integer.parseInt ( aString , radix ); // converts string to int using the base supplied
String aString = Integer.toString ( a, radix ); // converts string to int using the base supplied

// or Instance Methodes

int value      = anInteger.intValue ( );     // returns int value of Integer object
String aString = anInteger.toString (); // returns String of the Integer object


```
