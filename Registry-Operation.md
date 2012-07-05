## Registry Operation Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Get Registry Root Key
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));

### Set Registry String Data
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    bool suc = RegistryHelper::SetRegistryData(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"), _T("MyRegiData"));

### Set Registry Data
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    DWORD dArr[3]={10, 20, 30};
    bool suc = RegistryHelper::SetRegistryData(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"), REG_BINARY, dArr, sizeof(DWORD)*3);

### Get Registry String Data
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    EpTString retString;
    bool suc = RegistryHelper::GetRegistryData(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"),retString);

### Get Registry Data Size
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    unsigned int retByteSize = RegistryHelper::GetRegistryDataSize(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"));

### Get Registry Data
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    unsigned int sizeNeeded = RegistryHelper::GetRegistryDataSize(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"));
    DWORD *dArr = new DWORD[sizeNeeded/sizeof(DWORD)];
    DWORD retSize;
    unsigned int retByteSizeRead;
    unsigned long retRegType;
    bool suc = RegistryHelper::GetRegistryData(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"), sizeof(DWORD)*sizeNeeded, dArr, retByteSizeRead, retRegType);

### Delete Registry Value
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    RegistryHelper::DeleteRegistryValue(key, _T("SOFTWARE\\MySoftware\\"), _T("MyReg"));

### Delete Registry Key
    HKEY key = RegistryHelper::GetRegistryMode(_T("HKEY_LOCAL_MACHINE"));
    RegistryHelper::DeleteRegistryValue(key, _T("SOFTWARE\\MySoftware\\"));

