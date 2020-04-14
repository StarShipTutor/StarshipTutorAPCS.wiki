See also [tutorialspoint.com](https://www.tutorialspoint.com/data_structures_algorithms/insertion_sort_algorithm.htm)

## Concept

**Assume** an array of N items theArray[0] ... theArray[N - 1]

Divide theArray[] into a lower sorted part and an upper unsorted part delimited by : 

sortedSubarray[] = theArray[0] ... theArray[largestSortedIndex]

unsortedSubarray[] = theArray[largestSortedIndex + 1] ... theArray[N - 1]

**Goal** : Insert theArray[largestSortedIndex + 1] into sortedSubarray[]

Scan sortedSubarray[] to find insertLocationIndex

temp = theArray[largestSortedIndex + 1];

Move elements from theArray[insertLocationIndex] to theArray[largestSortedIndex] up one

theArray[insertLocationIndex] = temp;

largestSortedIndex++;

Repeat

At the end of N - 1 scans the array is sorted

## Algoritm
```
int[] X; 
int i, j, indexOfSmallestX;

for ( i = 0; i < X.length; i++ )
{
   indexOfSmallestX = i;
   for ( j = i + 1; j < X.length; j++ )
   {
       if (X[j] < X[indexOfSmallest] )
       {
          indexOfSmallestX = j; 
       }
    } // End for ( j )

   temp = X[i];
   X[i] = X[indexOfSmallest];
   X[indexOfSmallest] = temp;

}  // End for ( i )

```

## Java Code


