## Enhanced Binary Search

### Linking
    #include "epl.h"
    using namespace epl;

### Search an item from the list
    int arr[100];
    for(int trav=1; trav<=100; trav++)
    {
       arr=trav;
    }
    int retIdx;
    int *foundItem=BinarySearch(10, arr,100, Compare::CompFunc, retIdx); // returns (arr+9) and retIdx=9
