## XML File Operation Usage

### XMLFile Object Creation
    #include "epl.h"
    using namespace epl;
    ...
    XMLInfo xmlInfo;                   // this is optional
    xmlInfo.m_escapeValue=_T('\0');    // this indicates you don't want to use escape character within attribute / node value
                                       // default is '\\' to use escape character for attribute / node value
    xmlInfo.m_isWriteComment=true;     // this will write ex. <?xml version="1.0" encoding="UTF-8" ?> 
    xmlInfo.m_xmlEncoding=_T("UTF-8"); // encoding info
    xmlInfo.m_xmlVersion=_T("1.0");    // xml version
    XMLFile xmlFile(xmlInfo,FILE_ENCODING_TYPE_UTF8); // FILE_ENCODING_TYPE_UTF16LE, and FILE_ENCODING_TYPE_ANSI are also supported

### Loading From File
    xmlFile.LoadFromFile(_T("someXML.xml"));

### Saving To File
    xmlFile.SaveToFile(_T("someXML.xml"));

### Set new XMLInfo
    XMLInfo xmlInfo;                   // this is optional
    xmlInfo.m_escapeValue=_T('\\');    // this indicates you don't want to use escape character within attribute / node value
                                       // default is '\\' to use escape character for attribute / node value
    xmlInfo.m_isWriteComment=true;     // this will write ex. <?xml version="1.0" encoding="UTF-16" ?> 
    xmlInfo.m_xmlEncoding=_T("UTF-16"); // encoding info
    xmlInfo.m_xmlVersion=_T("1.0");    // xml version
    xmlFile.SetXMLInfo(xmlInfo);
    EpTString valueA;

### Get current XMLInfo
    XMLInfo xmlInfo = xmlFile.GetXMLInfo();

### Clear all xml data
    xmlInfo.Clear();

### Get all attribute values with given node name and attribute name 
    // if there are multiple node with name "myNode" and its attribute name "myAttr"
    // then this function returns all attribute values of all nodes found with that node name and attribute name
    vector<const TCHAR *> attrValues = xmlFile.GetAttrValue(_T("myNode"), _T("myAttr"));

### Set Node value with given node name and attribute name and attribute value
    // ex. <myNode myAttr="tmp1">notSpecial</myNode> --> <myNode myAttr="tmp1">special</myNode>
    xmlFile.SetNodeValue(_T("myNode"), _T("myAttr"), _T("tmp1"), _T("special"));

### Example
    struct ReportStruct{
       CString m_prodNo;
       CString m_moduleNo;
    };
    //MakeReportXML(const vector<ReportStruct> &successList,const vector<ReportStruct> &errorList)
    TCHAR *format=new TCHAR[200];
    XMLInfo xmlInfo;
    xmlInfo.m_escapeValue=_T('\0');
    xmlInfo.m_isWriteComment=true;
    xmlInfo.m_xmlEncoding=_T("UTF-8");
    xmlInfo.m_xmlVersion=_T("1.0");
    System::Memset(format,0,200*sizeof(TCHAR));
    System::STPrintf(format,200,_T("%d"),successList.size()+errorList.size());

    XMLFile *xmlFile=new XMLFile(xmlInfo,FILE_ENCODING_TYPE_UTF8);
    xmlFile->m_name=_T("reportlist");
    XNode *node=xmlFile->AppendChild(_T("result"));
    node->AppendAttr(_T("Total"),format);
    System::Memset(format,0,200*sizeof(TCHAR));
    System::STPrintf(format,200,_T("%d"),successList.size());
    node->AppendAttr(_T("Success"),format);
    System::Memset(format,0,200*sizeof(TCHAR));
    System::STPrintf(format,200,_T("%d"),errorList.size());
    node->AppendAttr(_T("Fail"),format);
  
    XNode *node2=xmlFile->AppendChild(_T("success_list"));
    for(int listTrav=0;listTrav<successList.size();listTrav++)
    {
       node=node2->AppendChild(_T("success"));
       node->AppendAttr(_T("Product_No"),successList.at(listTrav).m_prodNo.GetString());
       node->AppendAttr(_T("Module_No"),successList.at(listTrav).m_moduleNo.GetString());
    }
    node2=xmlFile->AppendChild(_T("error_list"));
    for(int listTrav=0;listTrav<errorList.size();listTrav++)
    {
       node=node2->AppendChild(_T("error"));
       node->AppendAttr(_T("Product_No"),successList.at(listTrav).m_prodNo.GetString());
       node->AppendAttr(_T("Module_No"),successList.at(listTrav).m_moduleNo.GetString());
    }

    CString xmlOutputFileName=m_xmlOutputPath;
    xmlOutputFileName.Append(_T("resultList.xml"));
    xmlFile->SaveToFile(xmlOutputFileName);	
    delete[] format;
    return xmlFile->GetXML();
* _For detailed XML usage, please see [XMLite](http://www.codeproject.com/Articles/3426/XMLite-simple-XML-parser) (especially "XNode" part.)_