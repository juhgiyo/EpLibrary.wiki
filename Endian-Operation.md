## Endian Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Swap short
    short swappedShort = Endian::ShortSwap(unSwappedShort);

### Swap unsigned short
    unsigned short swappedUShort = Endian::UShortSwap(unSwappedUShort);

### Swap int
    int swappedInt = Endian::IntSwap(unSwappedInt);

### Swap unsigned int
    unsigned int swappedUInt = Endian::UIntSwap(unSwappedUInt);

### Swap float
    float swappedFloat = Endian::FloatSwap(unSwappedFloat);

### Swap double
    double swappedDouble = Endian::DoubleSwap(unSwappedDouble);
