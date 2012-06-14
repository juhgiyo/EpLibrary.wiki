## Properties File Operation Usage

### PropertiesFile Object Creation
    #include "epl.h"
    using namespace epl;
    ...
    PropertiesFile propertyFile;

### Loading From File
    propertyFile.LoadFromFile(_T("someProperty.properties"));

### Saving To File
    propertyFile.SaveToFile(_T("someProperty.properties"));

### Accessing Properties Type1
    EpTString valueA;
    propertyFile.GetProperty(_T("propertyA"), valueA);

### Accessing Properties Type2
    EpTString valueA = propertyFile.GetProperty(_T("propertyA"));

### Accessing Properties Type3
    EpTString valueA =propertyFile[_T("propertyA")];

### Change Properties Value
    propertyFile.SetProperty(_T("propertyA"), _T("newValue"));

### Add New Property
    propertyFile.AddProperty(_T("newProperty"), _T("newPropertyValue"));

### Remove Property
    propertyFile.RemoveProperty(_T("propertyA"));