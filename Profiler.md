## Profiler Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Profile whole function
    void SomeClass::SomeFunc()
    {
       PROFILE_THIS(profiler);
       ...
       return;
    }

### Profile some portion of the function
    void SomeClass::SomeFunc()
    {
       Profiler profile;
       profile.Start();
       // Some Operation start
       ...
       // Some Operation end
       EpTime timeSpent = profile.Stop();
       return;
    }
