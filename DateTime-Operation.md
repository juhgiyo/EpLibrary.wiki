## DateTime Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Get Current DateTime
    SYSTEMTIME curDateTime = DateTimeHelper::GetCurrentDateTime();

### Get Difference between two SystemTimes in microsecond
    SYSTEMTIME startTime = DateTimeHelper::GetCurrentDateTime();
    ...
    SYSTEMTIME endTime = DateTimeHelper::GetCurrentDateTime();
    __int64 diffTime = DateTimeHelper::Diff(endTime, startTime);

### Get Absolute Difference between two SystemTimes in microsecond
    SYSTEMTIME startTime = DateTimeHelper::GetCurrentDateTime();
    ...
    SYSTEMTIME endTime = DateTimeHelper::GetCurrentDateTime();
    __int64 diffTime = DateTimeHelper::AbsDiff(endTime, startTime); // diffTime will never be negative value

### Get Date in String
    EpTString curDate = DateTimeHelper::DateToString(DateTimeHelper::GetCurrentDateTime());

### Get Time in String
    EpTString curTime = DateTimeHelper::TimeToString(DateTimeHelper::GetCurrentDateTime());

### Get DateTime in String
    EpTString curDateTime = DateTimeHelper::DateTimeToString(DateTimeHelper::GetCurrentDateTime());
