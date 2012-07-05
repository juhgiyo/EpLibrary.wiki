## Thread Safe Queue Usage

### Thread Safe Queue Creation
    #include "epl.h"
    using namespace epl;
    ...
    ThreadSafeQueue<int> tsQueue; // ThreadSafePQueue<int> tsQueue; for priority queue

### Inserting a data to queue
    tsQueue.Push(10);
    tsQueue.Push(5);
    tsQueue.Push(4);

### Pop the front
    int retData;
    tsQueue.Pop(retData);

### Get the front
    int retData;
    tsQueue.Front(retData);   

### Get the back
    int retData;
    tsQueue.Back(retData);  

### Erase a node
    int data = 5;
    tsQueue.Erase(data);

### Check if the data exists in the queue
    int data = 5;
    bool isExist = karyHeap.IsExist(data);

### Clear the queue
    karyHeap.Clear();

### Check if the queue is empty
    bool isEmpty = karyHeap.IsEmpty();

### Get the number data in the queue
    unsigned int nodeCount = karyHeap.Size();
