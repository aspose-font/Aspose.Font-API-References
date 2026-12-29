---
title: "System::Net::Dns::BeginGetHostByName metod"
linktitle: "BeginGetHostByName"
second_title: "Aspose.Font för C++"
description: "System::Net::Dns::BeginGetHostByName metod. Initierar en asynkron operation för att skapa en ny IPHostEntry-klassinstans med det angivna värdnamnet i C++."
type: docs
weight: 200
url: /sv/cpp/system.net/dns/begingethostbyname/
---
## Dns::BeginGetHostByName method


Initierar en asynkron operation för att skapa en ny IPHostEntry-klassinstans med det angivna värdnamnet.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostByName(String hostName, AsyncCallback requestCallback, System::SharedPtr<Object> stateObject)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| hostName | Sträng | Ett värdnamn. |
| requestCallback | AsyncCallback | En återuppringning som ska anropas när operationen slutförs. |
| stateObject | System::SharedPtr\<Object\> | Användarlevererade data som används för att unikt identifiera varje asynkron operation. |

### ReturnValue

Ett [IAsyncResult](../../../system/iasyncresult/)‑objekt som representerar den initierade asynkrona operationen.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
