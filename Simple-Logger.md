## Simple Logger Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Log the file name, function name, and line number at which the command is given
    LOG_THIS; //The log will be written to "simplelogger.dat" at end of application

### Log the file name, function name, and line number with a message at which the command is given
    LOG_THIS_MSG(_T("Server Retrying")); //The log will be written to "simplelogger.dat" at end of application

