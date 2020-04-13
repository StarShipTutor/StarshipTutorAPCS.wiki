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

Integer anInteger, anotherInteger;

String aString;

int value = Integer.compare     ( a, b );           // compares two ints a and b
int value = anInteger.compareTo ( anotherInteger ); // compares integer values of two Integers



// There are many methods for converting Integers to Strings and vis versa 

// Static Methodes

int radix; // in integer signifying the base, usually 2, 8, 10 or 16

int theValue   = Integer.parseInt ( aString , radix ); // converts string to int
String aString = Integer.toString ( a, radix );        // converts int to string 
String aString = Integer.toHexString ( a );            // converts int to Hex string 

// or Instance Methodes

int value      = anInteger.intValue ( ); // returns int value of Integer object
String aString = anInteger.toString ();  // returns String of the Integer object

```
See the full list at [docs.oracle.com](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/Integer.html#decode(java.lang.String))
