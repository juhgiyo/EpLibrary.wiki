## Random Class Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Get a random number
    int randNum = RANDOM_INSTANCE.GetRandom() / 100;

### Get a random number between two numbers
    int randNum = RANDOM_INSTANCE.GetRandom(10, 100); // returns a random number between 10 and 100 inclusive