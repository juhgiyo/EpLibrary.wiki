## Enhanced Merge Sort

### Linking
    #include "epl.h"
    using namespace epl;

### Sort the list
    int arr[100];
    for(int trav=1; trav<=100; trav++)
    {
       arr=trav;
    }
    MergeSort(arr,100, Compare::CompFunc);

### Different type of algorithm for sorting the list
    MergeSort(arr,100, Compare::CompFunc,MSORT_MODE_RECURSIVE);
    MergeSort(arr,100, Compare::CompFunc,MSORT_MODE_LOOP);