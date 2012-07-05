## Dynamic Array Usage

### Dynamic Array Creation
    #include "epl.h"
    using namespace epl;
    ...
    DynamicArray<int> dArr;

### Inserting a data to Dynamic Array
    dArr[100] = 80; // resize array with 101 elements and insert 80 to 101th element
    dArr.Resize(200); // resize array to 200 elements
    dArr.At(150)= 70;
    dArr+=79; // resize array to 201 elements, and insert 79 to 201th element. 
              // same as dArr.Append(79);

### Get the data with given index
    unsigned int idx = 100;
    int data;
    data=dArr.At(150); // returns 70
    ...
    int &data = dArr[idx]; // returns 80.
                           // if you change data after this data in the heap will be changed also.

### Resize the array
    dArr.Resize(300); // Resize the array to 300 elements

### Clear the array
    // this does NOT delete the physical memory
    dArr.Clear();

### Delete the array
    // this does delete the physical memory
    dArr.Delete();

### Append Type 1
    DynamicArray<int> dArr, dArr2;    
    dArr[3] =5;   // dArr = {0, 0, 0, 5}
    dArr[3] = 10; // dArr2 = {0, 0, 0, 10}
    dArr.Append(dArr2); // dArr will become {0, 0, 0, 5, 0, 0 ,0, 10}

### Append Type 2
    DynamicArray<int> dArr;    
    dArr[3] =5;   // dArr = {0, 0, 0, 5}
    int newData = 10;
    dArr.Append(newData); // dArr will become {0, 0, 0, 5, 10}

### Check if the array is empty
    bool isEmpty = dArr.IsEmpty();

### Get the number data in the array 
    unsigned int dataCount = dArr.Size();

### Get the array pointer
    int * arr = &(dArr.At(0));