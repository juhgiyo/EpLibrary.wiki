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

### Server Start/Stop Example
 
    #include "SomeServer.h"
    SomeServer m_server;
    ...
    m_server.SetPort(_T("1020")); // Optional, but this must be done before starting the server
    if(m_server.StartServer())
    {
       // server started
    }
    else
    {
       // server failed starting
    }

    ...
    if(m_server.IsServerStarted()) // check if server is started
    {
       m_server.StopServer();  // Disconnect all clients connected and stop listening
    }
* * _Note that a server object creates one "listening thread", and for each client connected, the "listening thread" creates a thread to communicate with the client._