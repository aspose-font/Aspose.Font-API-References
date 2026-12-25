---
title: "System::Net::Dns::BeginGetHostAddresses-Methode"
linktitle: "BeginGetHostAddresses"
second_title: "Aspose.Font für C++"
description: "System::Net::Dns::BeginGetHostAddresses-Methode. Startet eine asynchrone Operation zur Erstellung einer neuen IPHostEntry-Klasseninstanz unter Verwendung der angegebenen Zeichenkette, die einen Hostnamen oder eine IP-Adresse enthält, in C++."
type: docs
weight: 100
url: /de/cpp/system.net/dns/begingethostaddresses/
---
## Dns::BeginGetHostAddresses method


Startet eine asynchrone Operation zum Erstellen einer neuen IPHostEntry-Klasse-Instanz unter Verwendung der angegebenen Zeichenkette, die einen Hostnamen oder eine IP-Adresse enthält.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostAddresses(String hostNameOrAddress, AsyncCallback requestCallback, System::SharedPtr<Object> state)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| hostNameOrAddress | String | Eine Zeichenkette, die einen Hostnamen oder eine IP-Adresse enthält. |
| requestCallback | AsyncCallback | Ein Callback, das aufgerufen wird, wenn der Vorgang abgeschlossen ist. |
| Zustand | System::SharedPtr\<Object\> | Vom Benutzer bereitgestellte Daten, die verwendet werden, um jede asynchrone Operation eindeutig zu identifizieren. |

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
