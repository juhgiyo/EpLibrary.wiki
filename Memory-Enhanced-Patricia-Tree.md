## Memory Enhanced Patricia Tree Usage

### Patricia Tree Creation
    #include "epl.h"
    using namespace epl;
    ...
    PatriciaTree<TCHAR,int,_T('\0')> patriciaTree;

### Inserting a node with string and data pair to Patricia Tree
    patriciaTree.Insert(_T("hello"), 10);
    patriciaTree.Insert(_T("hi"), 5);
    patriciaTree.Insert(_T("who's there"), 8);

### Get the data of the node with given string
    TCHAR findString = _T("hello");
    int retData;
    bool suc = patriciaTree.Find(findString, retData); // data will be returned if the string exists
    ...
    int &data = patriciaTree[findString];         // exception will occur if string does not exist.
                                                 // if you change data after this data in the tree will be changed also.

### Erase a node
    TCHAR *eraseString = _T("hello");
    patriciaTree.Erase(eraseString );

### Clear the tree
    karyHeap.Clear();

### Check if the tree is empty
    bool isEmpty = patriciaTree.IsEmpty();

### Get the number node in the tree
    unsigned int nodeCount = patriciaTree.Size();
