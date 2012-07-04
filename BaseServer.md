## BaseServer Usage

### Linking
    // SomeServer.h
    #include "epl.h"
    using namespace epl;


### Server Declaration Example
    class SomeServer : public BaseServer
    {
    public:
       SomeServer(const TCHAR * port=_T("1234"));
       SomeServer(const SomeServer b);
       virtual ~SomeServer();
       SomeServer & operator=(const SomeServer&b)
       {
          return *this;
       }
    protected:
       virtual BaseServerWorker* createNewWorker();
    };
   
### Server Implementation Example
    #include "SomeServer.h"
    #include "SomeServerWorker.h"
    SomeServer::SomeServer(const TCHAR * port) :BaseServer(port)
    {
    }
    
    SomeServer::SomeServer(const SomeServer& b):BaseServer(b)
    {
    }
    
    SomeServer::~SomeServer()
    {
    }

    BaseServerWorker* SomeServer::createNewWorker()
    {
       // create new worker that is related to SomeServer and return the pointer
       // this will automatically deleted when Server stops or Client disconnects
       return new SomeServerWorker();
    }
* _For SomeServerWorker.h implementation, please see [BaseServerWorkerEx](https://github.com/juhgiyo/EpLibrary/wiki/BaseServerWorkerEx) or [BaseServerWorkerSimple](https://github.com/juhgiyo/EpLibrary/wiki/BaseServerWorkerSimple)_