## Console Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Giving Command Type1 (Wait until console operation to be done)
    EpTString command=_T("notepad myText.txt");
    EpTString result = ConsoleHelper::ExecuteConsoleCommand(command);

### Giving Command Type2 (No waiting)
    EpTString command=_T("C:\\Program Files\\Internet Explorer\\iexplorer.exe ");
    command.append(_T("http://github.com"));
    EpTString result = ConsoleHelper::ExecuteConsoleCommand(command, false);

### Shell Execute Program
    EpTString command=_T("C:\\Program Files\\Internet Explorer\\iexplorer.exe");
    ConsoleHelper::ExecuteProgram(command);
