## Folder Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Open up Choose Folder Dialog
    // SomeDlg.cpp
    ...
    EpTString pathChosen;
    if(FolderHelper::ChooseFolder(NULL, _T("Choose output folder."), pathChosen)
    {
       // pathChosen contains the folder chosen by the user
    }
    else
    {
       // user canceled the operation
    }

### Check whether path exists or not
    bool isPathExist = FolderHelper::IsPathExist(_T("C:\\MyTemp"));

### Create new folder
    bool suc = FolderHelper::CreateFoler(_T("C:\\MyTemp"));

### Delete folder
    FolderHelper::DeleteFoler(_T("C:\\MyTemp"));

### GetSpecialFolderPath
    EpTString retPath;
    bool suc = FolderHelper::GetSpecialFolderPath(CSIDL_APPDATA, false, retPath);

### Copy a file
    // copy myText.txt file from C Drive to D Drive
    bool suc = FolderHelper::CopyTheFile(_T("C:\\myText.txt"), _T("D:\\myText.txt"));

### Get a file length in byte size
    unsigned int fileByteSize = FolderHelper::GetActualFileLength(_T("C:\\myText.txt"));

### Get a module file name in full path
    EpTString moduleFilePath = FolderHelper::GetModuleFileName(); // ex. return _T("C:\\MyProgram\\myProgram.exe")

### Get a module file directory in full path
    // without module file name
    EpTString moduleFileDirectory = FolderHelper::GetModuleFileDirectory(); // ex. return _T("C:\\MyProgram\\")

### Get a path only without file name
    TCHAR *someFileName = _T("C:\\MyTempFolder\\myText.txt");
    ...
    EpTString pathOnly = FolderHelper::GetPathOnly(someFileName); // return _T("C:\\MyTempFolder\\")