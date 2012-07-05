## K-ary Heap Usage

### K-ary Heap Creation
    #include "epl.h"
    using namespace epl;
    ...
    KAryHeap<int,unsigned int> karyHeap;

### Inserting a node to K-ary Heap
    karyHeap.Push(-1, 10);
    karyHeap.Push(0, 5);
    karyHeap.Push(11, 4);

### Pop the front
    int retKey;
    unsigned int retData;
    karyHeap.Pop(retKey, retData);

### Get the front
    int retKey;
    unsigned int retData;
    karyHeap.Front(retKey, retData);   
    ...
    Pair<int, unsigned int> frontPair = karyHeap.Front();

### Get the data of the node with given key
    int key = 5;
    unsigned int data;
    karyHeap.GetData(key, data); // data will be returned if the key exists
    ...
    unsigned int &data = karyHeap.GetData(key); // exception will occur if key does not exist.
                                                // if you change data after this data in the heap will be changed also.
    ...
    unsigned int &data = karyHeap[key];         // exception will occur if key does not exist.
                                                // if you change data after this data in the heap will be changed also.

### Change the data of the node in the heap
    int key = 5;
    unsigned int newData=100;    
    karyHeap.ChangeData(key, newData); // data with key = 5 will be changed to 100.

### Change the key of the node in the heap
    int key = 5;
    int newKey = 10;
    karyHeap.ChangeKey(key, newKey); // the node with key = 5 will be changed to key = 10.
                                     // the structure of the heap will be changed too.

### Erase a node
    int key = 5;
    karyHeap.Erase(key);

### Clear the heap
    karyHeap.Clear();

### Check if the heap is empty
    bool isEmpty = karyHeap.IsEmpty();

### Get the number node in the heap
    unsigned int nodeCount = karyHeap.Size();
