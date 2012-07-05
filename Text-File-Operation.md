## Text File Operation Usage

### TextFile Object Creation
    #include "epl.h"
    using namespace epl;
    ...
    TextFile textFile;

### Loading From File
    textFile.LoadFromFile(_T("someText.txt"));

### Saving To File
    textFile.SaveToFile(_T("someText.txt"));

### Get all text from text file loaded
    EpTString text = textFile.GetText();

### Set the text to text file loaded
    EpTString text = _T("Blah Blah\nBlahBlah\n");
    textFile.SetText(text.c_str());

### Clear the Text
    textFile.Clear();
