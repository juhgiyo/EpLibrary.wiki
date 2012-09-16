## Semaphore Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Declaring Semaphore Object
    ...
    BaseLock * pLock = new Semaphore(); //OR  Semaphore cLock;

### Declaring Semaphore Object with initial lock count
    ...
    BaseLock * pLock = new Semaphore(2); //OR  Semaphore cLock(2); // default is 1
   
### Declaring Semaphore Object for using across process
    ...
    BaseLock * pLock = new Semaphore(1, _T("SemName")); //OR  Semaphore cLock(1, _T("SemName"));

### Semaphore Usage Type1 (Whole Structure Body Lock)
    void SomeFunc()
    {
       LockObj lock(pLock); //OR LockObj lock(&cLock);
       ...
    } // Lock is auto-released when exiting the function.

### Semaphore Usage Type2 (Whole Structure Body Lock)
    void SomeFunc(bool doSomething)
    {
       ...
       if(doSomething)
       {
          LockObj lock(pLock); //OR LockObj lock(&cLock);
          ...
       }// Lock is auto-released when exiting the if-statement.
       ...
    } // Lock is auto-released when exiting the function.

### Semaphore Usage Type3 (Manual Lock)
    void SomeFunc(SomeClass *sClass)
    {
       ...
       pLock->Lock();   //OR cLock.Lock();
       ...
       pLock->Unlock(); //OR cLock.Unlock();
    }
   
### Semaphore Usage Type3 (Other Functionalities)
    ...
    if(pLock->TryLock()) //OR cLock.TryLock()
    {
       // Lock obtained
       ...
       pLock->Unlock(); //OR cLock.Unlock();
    }  
    ...
    if(pLock->TryLockFor(100)) //OR cLock.TryLockFor(100) // TryLock for 100 millisecond
    {
       // Lock obtained
       ...
       pLock->Unlock(); //OR cLock.Unlock();
    }  

### Semaphore Release
    ...
    pLock->Release( 2 ); // Release the semaphore with given count (2 in this case)
    ...

In case of "Debug Build", use with care since by calling this function, the debugger might indicate as deadlock even though it is not.