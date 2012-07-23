## Memory Enhanced Patricia Trie Usage

### Patricia Trie Creation
    #include "epl.h"
    using namespace epl;
    ...
    PatriciaTrie<TCHAR,int,_T('\0')> patriciaTrie;

### Inserting a node with string and data pair to Patricia Trie
    patriciaTrie.Insert(_T("hello"), 10);
    patriciaTrie.Insert(_T("hi"), 5);
    patriciaTrie.Insert(_T("who's there"), 8);

### Get the data of the node with given string
    TCHAR findString = _T("hello");
    int retData;
    bool suc = patriciaTrie.Find(findString, retData); // data will be returned if the string exists
    ...
    int &data = patriciaTrie[findString];         // exception will occur if string does not exist.
                                                 // if you change data after this data in the trie will be changed also.

### Erase a node
    TCHAR *eraseString = _T("hello");
    patriciaTrie.Erase(eraseString );

### Clear the trie
    karyHeap.Clear();

### Check if the trie is empty
    bool isEmpty = patriciaTrie.IsEmpty();

### Get the number node in the trie
    unsigned int nodeCount = patriciaTrie.Size();