## Endian Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Swap short
    short swappedShort = Endian::Swap(unSwappedShort);

### Swap unsigned short
    unsigned short swappedUShort = Endian::Swap(unSwappedUShort);

### Swap int
    int swappedInt = Endian::Swap(unSwappedInt);

### Swap unsigned int
    unsigned int swappedUInt = Endian::Swap(unSwappedUInt);

### Swap float
    float swappedFloat = Endian::Swap(unSwappedFloat);

### Swap double
    double swappedDouble = Endian::Swap(unSwappedDouble);