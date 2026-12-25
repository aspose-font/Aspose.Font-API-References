---
title: "Méthode System::Net::Sockets::TcpListener::BeginAcceptTcpClient"
linktitle: "BeginAcceptTcpClient"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Net::Sockets::TcpListener::BeginAcceptTcpClient. Initialise une opération d'acceptation asynchrone en C++."
type: docs
weight: 600
url: /fr/cpp/system.net.sockets/tcplistener/beginaccepttcpclient/
---
## TcpListener::BeginAcceptTcpClient method


Initie une opération d'acceptation asynchrone.

```cpp
System::SharedPtr<IAsyncResult> System::Net::Sockets::TcpListener::BeginAcceptTcpClient(AsyncCallback callback, System::SharedPtr<Object> state)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| rappel | AsyncCallback | Un rappel qui sera appelé lorsque l'opération se termine. |
| state | System::SharedPtr\<Object\> | Données fournies par l'utilisateur utilisées pour identifier de manière unique chaque opération de connexion asynchrone. |

### ReturnValue

Un objet [IAsyncResult](../../../system/iasyncresult/) représentant l'opération d'acceptation asynchrone initiée.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [TcpListener](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
