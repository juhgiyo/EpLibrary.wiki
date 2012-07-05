## Critical Section Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Declaring Critical Section Object
    ...
    BaseLock * pLock = new CriticalSectionEx(); //OR  CriticalSectionEx cLock;
   
### Critical Section Usage Type1 (Whole Structure Body Lock)
    void SomeFunc()
    {
       LockObj lock(pLock); //OR LockObj lock(&cLock);
       ...
    } // Lock is auto-released when exiting the function.

### Critical Section Usage Type2 (Whole Structure Body Lock)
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

### Critical Section Usage Type3 (Manual Lock)
    void SomeFunc(SomeClass *sClass)
    {
       ...
       pLock->Lock();   //OR cLock.Lock();
       ...
       pLock->Unlock(); //OR cLock.Unlock();
    }
   
### Critical Section Usage Type3 (Other Functionalities)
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
    