#include "epl.h"
#include "SomeWorker.h"
using namespace epl;

class SomeServer : public BaseServerEx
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
	virtual BaseServerWorkerEx* createNewWorker();

};



SomeServer::SomeServer(const TCHAR * port) :BaseServerEx(port)
{
	
}

SomeServer::SomeServer(const SomeServer& b):BaseServerEx(b)
{

}

SomeServer::~SomeServer()
{

}

BaseServerWorkerEx* SomeServer::createNewWorker()
{
	// create new worker that is related to SomeServer and return the pointer
        // this will automatically deleted when Server stops or Client disconnects
	return new SomeWorker();
}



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
	SomeInfo info;
};


#include "epl.h"

using namespace epl;

class SomeWorker:public BaseServerWorkerEx
{
public:
	SomeWorker();


	SomeWorker(const SomeWorker& b);

	virtual ~SomeWorker();
	
	SomeWorker & operator=(const SomeWorker&b)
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



#include "SomePacketInfo.h"
#include "PacketProcessor.h"

using namespace epl;

SomeWorker::SomeWorker():BaseServerWorkerEx()
{

}


SomeWorker::SomeWorker(const ConverterWorker& b):BaseServerWorkerEx(b)
{

}

SomeWorker::~SomeWorker()
{

}

void SomeWorker::parsePacket(const Packet &packet)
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
		packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),someString.GetLength()*sizeof(TCHAR));
		sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
		Send(sendPacket);
		packetContainer=PacketContainer<SendPacket>();
		packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_ENDOFPROCESS;
		sendPacket=Packet(reinterpret_cast<const void*>(packetContainer.GetPacketPtr()),packetContainer.GetPacketByteSize(),false);
		Send(sendPacket);
		break;
	case RECEIVE_PACKET_TYPE_DOSOMETHING2:
		PacketProcessor.Process(container.GetPacketPtr()->info);    // Process with received data

		packetContainer=PacketContainer<SendPacket>();
		packetContainer.GetPacketPtr()->packetType=SEND_PACKET_TYPE_DIDSOMETHING2;
		CString someString=_T("Hello");
		packetContainer.SetArray(reinterpret_cast<const char*>(someString.GetString()),someString.GetLength()*sizeof(TCHAR));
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











#include "epl.h"
using namespace epl;
class SomeClient:public BaseClientEx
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



SomeClient::SomeClient():BaseClientEx()
{

}

SomeClient::SomeClient(const ConverterClient& b):BaseClientEx(b)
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

	CString message;
	switch(container.GetPacketPtr()->packetType)
	{
	case RECEIVE_PACKET_TYPE_MESSAGE:
		serverString=reinterpret_cast<wchar_t*>(container.GetArray());
		
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.GetWindowText(origMessage);
		origMessage.Append(serverString);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetWindowText(origMessage);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetSel(0,-1);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetSel(-1);
		break;
	case RECEIVE_PACKET_TYPE_MESSAGEBOX:
		serverString=reinterpret_cast<wchar_t*>(container.GetArray());
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->MessageBox(serverString.GetString(),_T("Error"),MB_OK|MB_ICONERROR);
		break;
	case RECEIVE_PACKET_TYPE_RECEIVEPREEOLIST:
		serverString=reinterpret_cast<wchar_t*>(container.GetArray());
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_cbbPreEOList.ResetContent();
		while(getLine(serverString,line,serverString))
		{
			if(line.Find(_T("EO01:"))>=0)
			{
				preEoList.push_back((TCHAR*)line.GetString());
				((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_cbbPreEOList.AddString((TCHAR*)line.GetString());
			}
		}

		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.GetWindowText(origMessage);
		if(preEoList.size())
		{
			((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_cbbPreEOList.SetCurSel(0);
			message=_T("결재대상 문서가 ");
			message.AppendFormat(_T("%d"),preEoList.size());
			message.Append(_T("건 있습니다.\r\n\r\n"));
		}
		else
		{
			message=_T("결재대상 문서가 없습니다.\r\n\r\n");
		}
		origMessage.Append(message);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetWindowText(origMessage);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetSel(0,-1);
		((CV5ConverterClientDlg*)CLIENT_PROPERTIES_INSTANCE.GetDialog())->m_tbMessage.SetSel(-1);
		CLIENT_PROPERTIES_INSTANCE.SetPreEOList(preEoList);

		break;
	case RECEIVE_PACKET_TYPE_ERRORXML:
		fileName=container.GetPacketPtr()->fileName;
		fileName.Replace(_T(':'),_T('_'));
		serverString=reinterpret_cast<wchar_t*>(container.GetArray());
		
		vpi.chXMLEscape=_T('\0');
		file.Load(serverString.GetString(),&vpi);
		file.SaveToFile(fileName.GetString());
		command=_T("C:\\Program Files\\Internet Explorer\\IEXPLORE.exe ");
		command.Append(FolderHelper::GetModuleFileDirectory().c_str());
		command.Append(fileName);
		ConsoleHelper::ExecuteConsoleCommand(command,false,false);
		break;
	case RECEIVE_PACKET_TYPE_TEXT:
		fileName=container.GetPacketPtr()->fileName;
		serverString=reinterpret_cast<wchar_t*>(container.GetArray());

		textFile.SetText(serverString.GetString());
		textFile.SaveToFile(fileName.GetString());

		command=_T("notepad ");
		command.Append(FolderHelper::GetModuleFileDirectory().c_str());
		command.Append(fileName);
		ConsoleHelper::ExecuteConsoleCommand(command,false,false);
		break;
	case RECEIVE_PACKET_TYPE_ENDOFPROCESS:
		// Transmission from the server is done
                ...
		break;
	default:
		//TODO: Message Output for Error
		break;
	}
}












