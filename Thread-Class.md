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

### Declare contructors, copy-constructor, copy operator, and destructors
For "BaseCallbackObject" usage, please see [here]().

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
By overriding "setArg" function, you can set the member variables when the thread "Start"s.

    class MyThreadClass:public Thread
    {
    public:
        ...
    private:
       virtual void setArg(void * a)
       {
          m_runType = (int)a;
       }
 
       int m_runType;
    }

### Override the setup function (Optional)
Override the "setup" function for preparing the thread function "execute".
When you "Start" the thread, the "setup" function will run before the "execute" function.

    class MyThreadClass:public Thread
    {
       ...
       virtual void setup()
       {
          m_runType--;
       }
 
       int m_runType;
    }


### Override the execute function
Override the "execute" function for your thread function.
When you "Start" the thread, the "execute" function, that you overrode, will run in different thread.

    class MyThreadClass:public Thread
    {
       ...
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