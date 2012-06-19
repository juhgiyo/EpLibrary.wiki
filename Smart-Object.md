## Console Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Declaring Smart Class
    class SomeClass : public SmartObject
    {
    public:
       SomeClass():SmartObject()
       {
          //Initialization
          ...
       }
       SomeClass(const ProfileManager& b):SmartObject(b)
       {
          //Initialization by copying
          ...
       }
       virtual ~SomeClass();
       ...
    };

### Smart Class Usage Type1 (General Purpose)
    SomeClass *someClass = new SomeClass(); // reference count = 1
    ...
    delete someClass;                       // deletion (Only allowed when reference count is 1)

### Smart Class Usage Type2 (Reference Management)
    void SomeFunc(SomeClass *sClass)
    {
       sClass->Retain();  // reference count =  2
       ...
       sClass->Release(); // reference count =  1
    }
    ... 
    void SomeOtherFunc()
    {
       SomeClass *someClass = new SomeClass(); // reference count = 1
       SomeFunc(someClass);
       someClass->Release();                   // reference count = 0, and auto-released
    }

### Smart Class Usage Type3
    SomeClass *someClass = new SomeClass(); // reference count = 1
    someClass->Retain();                    // reference count = 2
    ...
    someClass->Release();                   // reference count = 1
    delete someClass;                       // deletion (Only allowed when reference count is 1)


### Smart Class Usage Type3
    void SomeFunc(SomeClass *sClass)
    {
       sClass->Retain();  // reference count = 3
       ...
       sClass->Release(); // reference count = 2
    }
    ...
    SomeClass *someClass = new SomeClass(); // reference count = 1
    someClass->Retain();                    // reference count = 2
    SomeFunc(someClass);
    someClass->Release();                   // reference count = 1
    someClass->Release();                   // reference count = 0, and auto-release
