## Delegate
* Idea of the "Delegate" came up from [C# Delegate](http://msdn.microsoft.com/en-US/library/ms173172).
* However "Delegate" in EpLibrary only supports the functions with no parameter or one parameter.
* If you add functions to the Delegate, the functions will be queued in chronological order.

### Linking
    #include "epl.h"
    ...
    using namespace epl;

### Test Function Declaration
    int SomeFunc(TCHAR *name)
    {
       return 0;
    }

    int SomeFunc2(TCHAR *name)
    {
       return 1;
    }

    int SomeFunc3()
    {
       return 0;
    }

    int SomeFunc4()
    {
       return 1;
    }

    class FunctionHolder{
    public:
       static int Test(TCHAR* name)
       {
          return 3;
       }
       static int Test2()
       {
          return 4;
       }
    };

### Delegate Creation
    ...
    // for functions returning int and takes in TCHAR pointer
    Delegate<int,TCHAR*> delContainer(SomeFunc); 
    Delegate<int,TCHAR*> delContainer2(SomeFunc2);
    Delegate<int> delContainer3(SomeFunc3);
    Delegate<int> delContainer4(SomeFunc4);

### Add class static member function to the Delegate
    delContainer+=FunctionHolder::Test;
    delContainer3+=FunctionHolder::Test2;

### Add global function to the Delegate
    delContainer+=SomeFunc;
    delContainer3+=SomeFunc3;

### Add another Deleaget object to the Delegate
    delContainer+=delContainer2;
    delContainer3+=delContainer4;

### Remove class static member function from the Delegate
    delContainer==FunctionHolder::Test;
    delContainer3-=FunctionHolder::Test2;
* _Note that if there are multiple instances of "FunctionHolder::Test," all instances of "FunctionHolder::Test" in "delContainer" will be deleted_
* _Same idea holds for "FunctionHolder::Test2"_

### Remove global function from the Delegate
    delContainer+=SomeFunc;
    delContainer3+=SomeFunc3;
* _Note that if there are multiple instances of "SomeFunc," all instances of "SomeFunc" in "delContainer" will be deleted_
* _Same idea holds for "SomeFunc3"_

### Remove another Deleaget object from the Delegate
    delContainer-=delContainer2;
    delContainer3-=delContainer4;
* _Note that if there are multiple instances of functions of "delContainer2," all instances of functions of "delContainer2" in "delContainer" will be deleted (delContainer2 stays same)_
* _Same idea holds for "delContainer4"_

### Run the Delegate
    int retVal=delContainer(_T("hello"));
    int retVal2=delContainer3();
* _Note that the value returned will be the value returned from the last function of the Delegate_

### Clear the all functions in the Delegate
    delContainer.Clear();

### Check if the Delegate is empty
    bool isEmpty = delContainer.IsEmpty();

### Get the number functions in the Delegate
    unsigned int functionCount = delContainer.Size();