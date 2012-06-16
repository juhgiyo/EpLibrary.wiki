## Console Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Make Singleton Class
    // create a macro for easy usage
    #define SOMECLASS_INSTANCE epl::SingletonHolder<SomeClass>::Instance()

    class SomeClass
    {
        friend class SingletonClass<SomeClass>;
    public:
       void SomeFunc();
       ...
    private:
       // Constructor, Copy Constructor, Destructor MUST be declared as private
       SomeClass();
       SomeClass(const ProfileManager& b);
       virtual ~SomeClass();
    };

### Call singleton class for the operation
    void SomeOtherClass::SomeOtherFunc()
    {
       ...
       SOMECLASS_INSTANCE.SomeFunc();
       ...
    }
