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
## MyThreadClass Usage
* **Creation**
    
    ...
    MyThreadClass someClass;
    someClass.Start((void*)5); // create and start the thread right away
    ...
    OR
    ...
    someClass.Start((void*)5, Thread::THREAD_OPCODE_CREATE_SUSPEND); // create and suspend the thread
    ...
    someClass.Resume(); // start the thread

* **Suspend/Resume**
    ...
    someClass.Suspend(); // suspend the thread
    ...
    someClass.Resume(); // resume the thread

* **WaitFor**

    ...
    someClass.WaitFor(WAITTIME_INFINITE); // wait for infinite time until thread successfully terminates
    ...
    OR
    ...
    // someClass.WaitFor(100);            // Wait For 100 milliseconds and if thread not ended, return with error status
    ...
* **Termination**

    ...
    someClass.Terminate(); // unsafe terminate
    ...
    OR
    ...
    someClass.TerminateAfter(WAITTIME_INFINITE); // Wait for infinite time and then terminate
    // someClass.TerminateAfter(100);            // Wait For 100 milliseconds and if thread not ended, then terminate

* **Gets**
 
    ...
    ThreadID myThreadId= someClass.GetID();              // returns thread ID ** This is not a handle
    ...
    ThreadStatus myThreadStatus = someClass.GetStatus(); // returns the status of the thread id
    ...
    void * myArg = someClass.GetArg();                   // returns the argument of thread class
    ...
    BaseCallbackObject * callBackObj = someClass.GetCallbackObj(); // returns the callback object set

* **Sets**

    SomeCallBackObject myCallBackObj;
    ...
    someClass.SetCallbackObj(&myCallBackObj); // Sets the callback object
