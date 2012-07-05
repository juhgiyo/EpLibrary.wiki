## BaseServerWorker Extension Usage
* Idea of the "BaseServerWorkerEx" is communicating the packets with the client whatever the way you prefer.
* The client side must be implemented with [BaseClientEx](https://github.com/juhgiyo/EpLibrary/wiki/BaseClientEx)
* Send Receive Independent Model

### Packet Declaration
    // SomePacketInfo.h
    ...
    typedef enum _sendPacketType{
    SEND_PACKET_TYPE_DIDSOMETHING=0,
    SEND_PACKET_TYPE_DIDSOMETHING2,
    SEND_PACKET_TYPE_DIDSOMETHING3,
    SEND_PACKET_TYPE_ENDOFPROCESS,
    }SendPacketType;

    typedef enum _receivePacketType{
    RECEIVE_PACKET_TYPE_DOSOMETHING=0,
    RECEIVE_PACKET_TYPE_DOSOMETHING2,
    RECEIVE_PACKET_TYPE_DOSOMETHING3,
    }ReceivePacketType;

    struct SendPacket{
       SendPacketType packetType;
    };

    struct ReceivePacket{
       ReceivePacketType packetType;
       unsigned int magicNum;
    };

### Linking
    // SomeServerWorker.h
    #include "epl.h"
    #include "SomePacketInfo.h"
    using namespace epl;

### Server Worker Extension Declaration Example
    // SomeServerWorker.h
    class SomeServerWorker:public BaseServerWorkerEx
    {
    public:
       SomeServerWorker();
       SomeServerWorker(const SomeServerWorker& b);
       virtual ~SomeServerWorker();
       SomeServerWorker & operator=(const SomeServerWorker&b)
       {
          if(this!=&b)
          {
             BaseServerWorkerEx::operator =(b);
          }
          return *this;
       }
    protected:
       virtual void parsePacket(const Packet &packet);
    };

   
### Server Worker Extension Implementation Example
    // SomeServerWorker.cpp
    #include "SomeServerWorker.h"

    SomeServerWorker::SomeServerWorker():BaseServerWorkerEx()
    {
    }
    
    SomeServerWorker::SomeServerWorker(const ConverterWorker& b):BaseServerWorkerEx(b)
    {
    }

    SomeServerWorker::~SomeServerWorker()
    {
    }

    void SomeServerWorker::parsePacket(const Packet &packet)
    {
       //TODO: Parse Packet
       Packet sendPacket;
       PacketContainer<SendPacket> packetContainer;
       PacketContainer<ReceivePacket> container=PacketContainer<ReceivePacket>(reinterpret_cast<const void*>(packet.GetPacket()),packet.GetPacketByteSize(),false);
       switch(container.GetPacketPtr()->packetType)
       {
       case RECEIVE_PACKET_TYPE_DOSOMETHING:
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DIDSOMETHING;
          CString someString=_T("Hello");
          packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),(someString.GetLength()+1)*sizeof(TCHAR));
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_ENDOFPROCESS;
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          break;
       case RECEIVE_PACKET_TYPE_DOSOMETHING2:
          PacketProcessor.Process(container.GetPacketPtr()->magicNum);    // Process with received data
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DIDSOMETHING2;
          CString someString=_T("Hello");
          packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),(someString.GetLength()+1)*sizeof(TCHAR));
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_ENDOFPROCESS;
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          break;
       case RECEIVE_PACKET_TYPE_DOSOMETHING3:
          ...
          break;
       default:
          //TODO: Message Output for Error
          break;
       }
    }
* * _Note that each "parsePacket" function runs in different thread._