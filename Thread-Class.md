## Thread Class Usage

### Linking
    #include "epl.h"
    using namespace epl;

### Subclassing the Thread Class

    class MyThreadClass:public Thread
    {
       ...
    private:
       int m_runType;
    }

### Declare contructors and destructors

    class MyThreadClass:public Thread
    {
    public:
       MyThreadClass(BaseCallbackObject * callBackObj=NULL) :Thread(callBackObj)
       {
          m_runType = 0;
       }

       MyThreadClass(const MyThreadClass & b) : Thread(b)
       {
          m_runType = b.m_runType;
       }

       MyThreadClass &operator=(const MyThreadClass & b)
       {
          if(this!=&b)
          {
             Thread::operator =(b);
             m_runType = b.m_runType;
          }
          return *this;
       }

       virtual ~MyThreadClass() {}
       ...
    private:
       int m_runType;
    }

### Override the setArg function (Optional)

    class MyThreadClass:public Thread
    {
    public:
       MyThreadClass(BaseCallbackObject * callBackObj=NULL) :Thread(callBackObj)
       {
          m_runType = 0;
       }

       MyThreadClass(const MyThreadClass & b) : Thread(b)
       {
          m_runType = b.m_runType;
       }

       MyThreadClass &operator=(const MyThreadClass & b)
       {
          if(this!=&b)
          {
             Thread::operator =(b);
             m_runType = b.m_runType;
          }
          return *this;
       }

       virtual ~MyThreadClass() {}
       ...
    private:
       virtual void setArg(void * a)
       {
          m_runType = (int)a;
       }
 
       int m_runType;
    }


### Override the execute function

    class MyThreadClass:public Thread
    {
    public:
       MyThreadClass(BaseCallbackObject * callBackObj=NULL) :Thread(callBackObj)
       {
          m_runType = 0;
       }

       MyThreadClass(const MyThreadClass & b) : Thread(b)
       {
          m_runType = b.m_runType;
       }

       MyThreadClass &operator=(const MyThreadClass & b)
       {
          if(this!=&b)
          {
             Thread::operator =(b);
             m_runType = b.m_runType;
          }
          return *this;
       }

       virtual ~MyThreadClass() {}
       ...
    private:
       virtual void setArg(void * a)
       {
          m_runType = (int)a;
       }
  
       virtual void execute()
       {
          int someNum=0;
          while( someNum<100)
          {
             switch(m_runType)
             {
             case 0:
                runCount++;
                break;
             case 1:
                runCount=runCount+2;
                break;
             default:
                runCount=runCount+3;
                break;
             }
          }
       }
 
       int m_runType;
    }