## Enhanced Insertion Sort

### Linking
    #include "epl.h"
    using namespace epl;

### Sort the list
    int arr[100];
    for(int trav=1; trav<=100; trav++)
    {
       arr=trav;
    }
    InsertionSort(arr,0,99, Compare::CompFunc);