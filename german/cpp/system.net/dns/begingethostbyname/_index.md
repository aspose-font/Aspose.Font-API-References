---
title: "System::Net::Dns::BeginGetHostByName-Methode"
linktitle: "BeginGetHostByName"
second_title: "Aspose.Font für C++"
description: "System::Net::Dns::BeginGetHostByName-Methode. Startet einen asynchronen Vorgang, um eine neue Instanz der IPHostEntry-Klasse mit dem angegebenen Hostnamen in C++ zu erstellen."
type: docs
weight: 200
url: /de/cpp/system.net/dns/begingethostbyname/
---
## Dns::BeginGetHostByName method


Startet eine asynchrone Operation zum Erstellen einer neuen IPHostEntry-Klasse-Instanz unter Verwendung des angegebenen Hostnamens.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostByName(String hostName, AsyncCallback requestCallback, System::SharedPtr<Object> stateObject)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| hostName | String | Ein Hostname. |
| requestCallback | AsyncCallback | Ein Callback, das aufgerufen wird, wenn der Vorgang abgeschlossen ist. |
| stateObject | System::SharedPtr\<Object\> | Vom Benutzer bereitgestellte Daten, die verwendet werden, um jede asynchrone Operation eindeutig zu identifizieren. |

### ReturnValue

Ein [IAsyncResult](../../../system/iasyncresult/) Objekt, das die gestartete asynchrone Operation darstellt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
