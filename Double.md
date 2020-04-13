## Primitive Data Type - double

* Contains - IEEE 754 Floating Point Number
* Default - 0.0
* Size - 64
* Range ~ 1E-324 to 1E308

## Wrapper Class - Double

The wrapper class Double is used to crate an object out of a double.

There are many useful static and instance methods. Here are a few
```
double x, y;

Double aDouble, anotherDouble;

String aString;

int value = Double.compare    ( x, y );          // Static Method
int value = aDouble.compareTo ( anotherDouble ); // Instance Method

// Static Methods

int radix;  // an integer signifying the base, usually 2, 8, 10 or 16
int aDigit; // an integer for a digit ( e.g. 15 == F in Hex )

int  theValue = Character.digit    ( a, radix ); // converts char digit to integer value
char theChar  = Character.forDigit ( aDigit, radix ); // converts int value of digit to char 

// and Instance Methods

char theValue  = aCharacter.cahrValue (); // char value of Character object
String aString = aCharacter.toString ();  // String of the Character value

```
See the full list at [docs.oracle.com](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/Character.html)
