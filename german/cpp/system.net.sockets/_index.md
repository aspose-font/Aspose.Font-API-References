---
title: "System::Net::Sockets Namespace"
linktitle: "System::Net::Sockets"
second_title: "Aspose.Font für C++"
description: "Wie man das System::Net::Sockets Namespace in C++ verwendet."
type: docs
weight: 5600
url: /de/cpp/system.net.sockets/
---



## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [IPPacketInformation](./ippacketinformation/) | Stellt Informationen über das Paket dar. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../system/makeobject/) erstellt werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [LingerOption](./lingeroption/) | Gibt an, ob ein Socket nach einem Aufruf der Close()- oder Close()-Methoden verbunden bleibt. Außerdem wird der Zeitraum angegeben, in dem der Socket verbunden bleibt, wenn das Senden der Daten fortgesetzt wird. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../system/makeobject/) erstellt werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [NetworkStream](./networkstream/) | Bietet den zugrunde liegenden Datenstrom für den Netzwerkzugriff. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../system/makeobject/) erstellt werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [Socket](./socket/) | Die [Socket](./socket/) Klasse implementiert die Berkeley-Sockets-Schnittstelle. |
| [TcpClient](./tcpclient/) | Stellt einen Client für die TCP-Netzwerkdienste dar. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [TcpListener](./tcplistener/) | Stellt einen Listener für die TCP-Netzwerkdienste dar. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [UdpClient](./udpclient/) | Bietet User Datagram Protocol (UDP) Netzwerkdienste. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
## Enums

| Aufzählung | Beschreibung |
| --- | --- |
| [AddressFamily](./addressfamily/) | Enumeriert die Adressfamilien. |
| [IOControlCode](./iocontrolcode/) | Enumeriert die [IO](../system.io/) Steuercodes. |
| [ProtocolFamily](./protocolfamily/) | Enumeriert die Protokollfamilien. |
| [ProtocolType](./protocoltype/) | Enumeriert die Protokolltypen. |
| [SelectMode](./selectmode/) | Gibt den Modus zum Abfragen des Status des Sockets an. |
| [SocketError](./socketerror/) | Enumeriert die Socket-Fehlertypen. |
| [SocketFlags](./socketflags/) | Stellt konstante Werte für die Socket-Nachrichten bereit. |
| [SocketOptionLevel](./socketoptionlevel/) | Definiert Socket-Optionsebenen für die Klasse '[Socket](./socket/)' . |
| [SocketOptionName](./socketoptionname/) | Definiert Socket-Optionsnamen für die Klasse [Socket](./socket/). |
| [SocketShutdown](./socketshutdown/) | Definiert Konstanten, die von der Methode [Socket.Shutdown](./socket/shutdown/) verwendet werden. |
| [SocketType](./sockettype/) | Enumeriert die Socket-Typen. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [SocketException](./socketexception/) |  |
## Functions

| Funktion | Beschreibung |
| --- | --- |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
