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

    class MyThreadClass:public Thread
    {
    public:
       MyThreadClass() :Thread()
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
By overriding "setArg" function, you can set the member variables when the thread "Start".

_**- "setArg" function will be automatically called, when thread "Start".**_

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

_**- When you "Start" the thread, the "setup" function will run before the "execute" function.**_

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

_**- When you "Start" the thread, the "execute" function, that you overrode, will run in different thread.**_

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

### Override the onTerminated function
Override the "onTerminated" function for clean up after thread termination.

_**- if isInDeletion is true, then onTerminated is called within destructor!**_

_**- "onTerminated" will be called after thread absolutely terminated.**_

_**- "exitCode == 0"  indicates that the thread has been terminated successfully, and "exitCode == 1" indicates that thread has been unsafely terminated.**_

    class MyThreadClass:public Thread
    {
       ...
       virtual void onTerminated(unsigned long exitCode, bool isInDeletion)
       {
          System::OutputDebugString(_T("MyThreadClass::Thread is terminated!\r\n"));
       }
 
       int m_runType;
    }

## MyThreadClass Usage
### Creation
    
    ...
    MyThreadClass someClass;
    someClass.Start((void*)5); // create and start the thread right away
    ...
    OR
    ...
    someClass.Start((void*)5, Thread::THREAD_OPCODE_CREATE_SUSPEND); // create and suspend the thread
    ...
    someClass.Resume(); // start the thread

### Suspend/Resume
"Suspend" should be called only when the thread is in "Running" state.

"Resume" should be called only when the thread is in "Suspended" state.

    ...
    someClass.Suspend(); // suspend the thread
    ...
    someClass.Resume(); // resume the thread

### WaitFor
"WaitFor" should be called only when the thread is in "Running" state.

    ...
    someClass.WaitFor(WAITTIME_INFINITE); // wait for infinite time until thread successfully terminates
    ...
    OR
    ...
    someClass.WaitFor(100);               // Wait For 100 milliseconds and if thread not ended, return with error status
    ...
### Termination
"Terminate" or "TerminateAfter" should be called only when the thread is in "Running" state.

    ...
    someClass.TerminateAfter(WAITTIME_INFINITE); // Wait for infinite time and then terminate
    ...
    OR
    ...
    someClass.Terminate(); // unsafe terminate
    // someClass.TerminateAfter(100);            // Wait For 100 milliseconds and if thread not ended, terminate the thread unsafely

### Gets
Get the ID of the thread

    ...
    ThreadID myThreadId= someClass.GetID();              // returns thread ID (** This ID is not a handle)
Get the thread handle of the parent's thread

    ...
    ThreadHandle parentThreadHandle=someClass.GetParentThreadHandle(); // returns the thread handle of the parent
Get the thread ID of the parent's thread

    ...
    ThreadID parentThreadId=someClass.GetParentThreadID(); // returns the thread ID of the parent
Get the status of the thread

_**- The status will be one of "THREAD_STATUS_STARTED", "THREAD_STATUS_SUSPENDED," and "THREAD_STATUS_TERMINATED."**_

    ...
    ThreadStatus myThreadStatus = someClass.GetStatus(); // returns the status of the thread
Get the exit code of the thread

_**- 0  indicates that the thread has been terminated successfully, and 1 indicates that thread has been unsafely terminated.**_

    ...
    unsigned long exitCode = someClass.GetExitCode(); // returns the exit code of the thread
                                                      // 0 means successful termination, 1 means unsafe termination
Get the argument of the thread

    ...
    void * myArg = someClass.GetArg();                   // returns the argument of thread class
    ...