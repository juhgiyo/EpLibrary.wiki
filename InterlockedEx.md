## Interlocked Extension Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Declaring Interlocked  Object
    ...
    BaseLock * pLock = new InterlockedEx(); //OR  InterlockedEx cLock;
   
### Interlocked  Usage Type1 (Whole Structure Body Lock)
    void SomeFunc()
    {
       LockObj lock(pLock); //OR LockObj lock(&cLock);
       ...
    } // Lock is auto-released when exiting the function.

### Interlocked Usage Type2 (Whole Structure Body Lock)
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

### Interlocked Usage Type3 (Manual Lock)
    void SomeFunc(SomeClass *sClass)
    {
       ...
       pLock->Lock();   //OR cLock.Lock();
       ...
       pLock->Unlock(); //OR cLock.Unlock();
    }
   
### Interlocked Usage Type3 (Other Functionalities)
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
    