---
title: "System::Net::Dns::BeginResolve metod"
linktitle: "BeginResolve"
second_title: "Aspose.Font för C++"
description: "System::Net::Dns::BeginResolve metod. Initierar en asynkron operation för att skapa en ny IPHostEntry-klassinstans med det angivna värdnamnet i C++."
type: docs
weight: 400
url: /sv/cpp/system.net/dns/beginresolve/
---
## Dns::BeginResolve method


Initierar en asynkron operation för att skapa en ny IPHostEntry-klassinstans med det angivna värdnamnet.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginResolve(String hostName, AsyncCallback requestCallback, System::SharedPtr<Object> stateObject)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| hostName | String | Ett värdnamn som används för att skapa en ny instans av klassen [IPHostEntry](../../iphostentry/). |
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
