## Array

## Variable Declaration and Initialization

```
int[] data = { 1, 2, 3};

or
   int[] data;
   data = new int[] { 1, 2, 3};
or 
   int[] data;
   data = new int[3];
   data[0] = 1;
   data[1] = 2;
   data[2] = 3;

// Arrays are Iterable

   int[] data = { 1, 2, 3};
   for (int arrayValue : data)
   {
      System.out.println( arrayValue );
   }

```

## Some Useful Static Methods
```
import java.util.Arrays;

boolean Arrays.equals   ( anArray, anotherArray );
int[]   Arrays.copyOf   ( int[] anArray, newLength);
String  Arrays.toString ( anArray );

// Search and Sort

int index = Arrays.binarySearch​ ( int[] anArray, int key);  // search
            Arrays.sort​         ( int[] anArray );          // sort


```

