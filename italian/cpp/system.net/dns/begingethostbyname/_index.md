---
title: "Metodo System::Net::Dns::BeginGetHostByName"
linktitle: "BeginGetHostByName"
second_title: "Aspose.Font per C++"
description: "Metodo System::Net::Dns::BeginGetHostByName. Avvia un'operazione asincrona per creare una nuova istanza della classe IPHostEntry utilizzando il nome host specificato in C++."
type: docs
weight: 200
url: /it/cpp/system.net/dns/begingethostbyname/
---
## Dns::BeginGetHostByName method


Avvia un'operazione asincrona per creare una nuova istanza IPHostEntry-class utilizzando il nome host specificato.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostByName(String hostName, AsyncCallback requestCallback, System::SharedPtr<Object> stateObject)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| hostName | Stringa | Un nome host. |
| requestCallback | AsyncCallback | Una callback da chiamare quando l'operazione è completata. |
| stateObject | System::SharedPtr\<Object\> | Dati forniti dall'utente usati per identificare in modo univoco ogni operazione asincrona. |

### ReturnValue

Un oggetto [IAsyncResult](../../../system/iasyncresult/) che rappresenta l'operazione asincrona avviata.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
