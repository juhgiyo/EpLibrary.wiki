## Prime Number Operation

### Linking
    #include "epl.h"
    using namespace epl;

### Check if the given number is prime number
    bool isPrime = PrimeNum::IsPrime(17); // returns true
    isPrime = PrimeNum::IsPrime(15); // returns false

### Get next coming up prime number of given number
    unsigned int nextPrime = PrimeNum::NextPrime(15); // returns 17
    nextPrime = PrimeNum::NextPrime(3); // returns 5
