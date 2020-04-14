See also [tutorialspoint.com](https://www.tutorialspoint.com/data_structures_algorithms/insertion_sort_algorithm.htm)

## Concept

**Assume** an array of N items theArray[0] ... theArray[N - 1]

Divide theArray[] into a lower sorted part and an upper unsorted part delimited by : 

sortedSubarray[] = theArray[0] ... theArray[largestSortedIndex]

unsortedSubarray[] = theArray[largestSortedIndex + 1] ... theArray[N - 1]

**Goal** : Insert theArray[largestSortedIndex + 1] into sortedSubarray[]

Scan sortedSubarray[] to find insertLocationIndex

tempValue = theArray[largestSortedIndex + 1];

Move elements from theArray[insertLocationIndex] to theArray[largestSortedIndex] up one

theArray[insertLocationIndex] = tempValue;

largestSortedIndex++;

Repeat

At the end of N - 1 scans the array is sorted

## Algoritm
```
// Variables for Data Values

int[] theArray; 
int tempValue;

// Variables for Array indexes

int largestSortedIndex, insertLocationIndex;

for ( 
       largestSortedIndex = 0; 
       largestSortedIndex < theArray.length;
       largestSortedIndex ++
    )
{

   // scan sorted subarray for insertion location of tempValue

   tempValue = theArray[largestSortedIndex + 1];
   for ( 
          insertLocationIndex = 0;
          insertLocationIndex < largestSortedIndex;
          insertLocationIndex++
       )
   {
       while (
                theArray[insertLocationIndex] < tempValue
                &&
                insertLocationIndex < largestSortedIndex
             )
       {
          insertLocationIndex++; 
       } // End While

        // Shuffle up array values to make room for insertion of tempValue

       for ( int i = largestSortedIndex + 1; i > largestSortedIndex; i--)
       {
          theArray[i + 1] = theArray[i]; 

       } // End for ( i )

       theArray[insertLocationIndex] = tempValue; // Do the insertion

    } // End for ( insertLocationIndex )

   temp = X[i];
   X[i] = X[indexOfSmallest];
   X[indexOfSmallest] = temp;

}  // End for ( i )

```

## Java Code


