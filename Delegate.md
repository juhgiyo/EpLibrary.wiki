## Delegate
* Idea of the "Delegate" came up from [C# Delegate](http://msdn.microsoft.com/en-US/library/ms173172).
* However "Delegate" in EpLibrary only supports the functions with no parameter or one parameter.

### Linking
    #include "epl.h"
    ...
    using namespace epl;

### Simple Client Declaration Example
    // SomeClient.h
    class SomeClient:public BaseClientSimple
    {
    public:
       SomeClient();
       SomeClient(const SomeClient& b);
       virtual ~SomeClient();
       SomeClient & operator=(const SomeClient&b)
       {
          return *this;
       }
       virtual void parsePacket(const Packet &packet );
    };

### Simple Client Implementation Example
    // SomeClient.cpp
    SomeClient::SomeClient():BaseClientSimple()
    {
    }
    
    SomeClient::SomeClient(const SomeClient& b):BaseClientSimple(b)
    {
    }
    
    SomeClient::~SomeClient()
    {
    }
    
    void SomeClient::parsePacket(const Packet &packet )
    {
       Packet sendPacket;
       PacketContainer<SendPacket> packetContainer;
       PacketContainer<ReceivePacket> container=PacketContainer<ReceivePacket>(reinterpret_cast<const void*>(packet.GetPacket()),packet.GetPacketByteSize(),false);

       switch(container.GetPacketPtr()->packetType)
       {
       case RECEIVE_PACKET_TYPE_DIDSOMETHING:
          _tprintf(_T("%s"), (TCHAR*)container.GetArray());
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DOSOMETHING2;
          packetContainer.GetPacketPtr()->magicNum = 2;
          CString someString=_T("Hello back");
          packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),(someString.GetLength()+1)*sizeof(TCHAR));
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          break;
       case RECEIVE_PACKET_TYPE_DIDSOMETHING2:
          _tprintf(_T("%s"), (TCHAR*)container.GetArray());
          packetContainer=PacketContainer<SendPacket>();
          packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DOSOMETHING3;
          packetContainer.GetPacketPtr()->magicNum = 3;
          CString someString=_T("Hello back");
          packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),(someString.GetLength()+1)*sizeof(TCHAR));
          sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
          Send(sendPacket);
          break;
       case RECEIVE_PACKET_TYPE_DIDSOMETHING3:
          ...
          break;
       default:
          //TODO: Message Output for Error
          break;
       }
    }

### Client Connect/Disconnect Example
 
    #include "SomeClient.h"
    SomeClient m_client;
    ...
    m_client.SetHostName(_T("11.222.33.44"));
    m_client.SetPort(_T("1020")); // Must be same as server side port setting, but this must be done before connecting to server
    if(m_client.Connect())
    {
       // connected to server
       PacketContainer<SendPacket> packetContainer=PacketContainer<SendPacket>();
       packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DOSOMETHING;
       Packet sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
        if(!m_client.Send(sendPacket))
        {
           // send failed
        }
    }
    else
    {
       // connection failed
    }

    ...
* _Also see [C# Delegate]( http://msdn.microsoft.com/en-US/library/ms173172 )_