## Primitive Data Type - char

* Contains - Unicode character 
* Default - \u0000
* Size - 16 bits
* Range - \u0000 to \uFFFF

## Wrapper Class - Character

The wrapper class Character is used to crate an object out of a char.

There are many useful static and instance methods. Here are a few
```
char a, b;

Character aCharacter, anotherCharacter;

String aString;

int value = Character.compare    ( a, b );             // Static Method
int value = aCharacter.compareTo ( anotherCharacter ); // Instance Method

// There are many methods for converting Boolean to Strings and vis versa 

// Static Methods

boolean theValue = Boolean.parseBoolean ( aString ); // converts string to boolean
String aString   = Boolean.toString ( a );           // converts boolean to string 

// and Instance Methods

char theValue  = aCharacter.cahrValue (); // char value of Character object
String aString = aCharacter.toString ();  // String of the Character value

```
See the full list at [docs.oracle.com](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/Character.html)
