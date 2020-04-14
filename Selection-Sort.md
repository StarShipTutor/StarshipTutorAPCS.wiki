## Concept

Assume an array of N items X[0] ... X[N - 1]

Scan the array from X[0] to X[N - 1] using index i
If the current item X[i] < X[0] then swap X[i] and X[0]
Making X[0] the smallest item found so far
After all N items have been scanned X[0] is the smallest item in the array

Now start with X[1] and repeat
At the end of that scan X[0] is the smallest and X[1] is the second smallest
At the end of N - 1 scans the array is sorted

## Algoritm
```
int[] X; 
int i, j;

for ( i = 0; i < X.length; i++ )
{
   for ( j = i; j < X.length; j++ )
   {
       if (X[j] < X[i] )
       {
          temp = X[j];
          X[j] = x[i];
          X[i] = temp;
       }
    }
}
```

## Java Code



