## Enhanced Quick Sort

### Linking
    #include "epl.h"
    using namespace epl;

### Sort the list
    int arr[100];
    for(int trav=1; trav<=100; trav++)
    {
       arr=trav;
    }
    QuickSort(arr,100, Compare::CompFunc);

### Different type of algorithm for sorting the list
    QuickSort(arr,100, Compare::CompFunc,QSORT_MODE_STL);
    QuickSort(arr,100, Compare::CompFunc,QSORT_MODE_RECURSIVE);
    QuickSort(arr,100, Compare::CompFunc,QSORT_MODE_LOOP);

### Optimizing Quick Sort
    /// minSize (the last parameter) is the minimum size of array for the quick sort to use the insertion sort
    /// minSize is NOT used when the mode is QSORT_MODE_STL
    QuickSort(arr,100, Compare::CompFunc,QSORT_MODE_RECURSIVE,5);
    ...
    QuickSort(arr,100, Compare::CompFunc,QSORT_MODE_LOOP,10);