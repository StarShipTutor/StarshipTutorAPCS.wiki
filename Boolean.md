## Primitive Data Type - boolean

* Contains - true or false
* Default - false
* Size - 1 bit
* Range - NA

## Wrapper Class - Boolean

The wrapper class Boolean is used to crate an object out of a boolean.

There are many useful static and instance methods. Here are a few
```
boolean a, b;

Boolean aBoolean, anotherBoolean;

String aString;

int value = Boolean.compare    ( a, b );           // Static Method
int value = aBoolean.compareTo ( anotherBoolean ); // Instance Method

// There are many methods for converting Integers to Strings and vis versa 

// Static Methods

int radix; // in integer signifying the base, usually 2, 8, 10 or 16

int theValue   = Integer.parseInt ( aString , radix ); // converts string to int
String aString = Integer.toString ( a, radix );        // converts int to string 
String aString = Integer.toHexString ( a );            // converts int to Hex string 

// and Instance Methods

int value      = anInteger.intValue ( ); // returns int value of Integer object
String aString = anInteger.toString ();  // returns String of the Integer object

```
See the full list at [docs.oracle.com](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/Integer.html)
