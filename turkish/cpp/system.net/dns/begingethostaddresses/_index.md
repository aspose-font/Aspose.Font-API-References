---
title: "System::Net::Dns::BeginGetHostAddresses yöntemi"
linktitle: "BeginGetHostAddresses"
second_title: "Aspose.Font C++ için"
description: "System::Net::Dns::BeginGetHostAddresses yöntemi. Belirtilen dizeyi kullanarak, bir ana bilgisayar adı veya IP adresi içeren yeni bir IPHostEntry-sınıfı örneği oluşturmak için C++'ta eşzamansız bir işlem başlatır."
type: docs
weight: 100
url: /tr/cpp/system.net/dns/begingethostaddresses/
---
## Dns::BeginGetHostAddresses method


Belirtilen ana bilgisayar adı veya IP adresi içeren dizeyi kullanarak yeni bir IPHostEntry-class örneği oluşturmak için asenkron bir işlem başlatır.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostAddresses(String hostNameOrAddress, AsyncCallback requestCallback, System::SharedPtr<Object> state)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| hostNameOrAddress | Dize | Bir ana bilgisayar adı veya IP adresi içeren bir dize. |
| requestCallback | AsyncCallback | İşlem tamamlandığında çağrılacak bir geri arama. |
| durum | System::SharedPtr\<Object\> | Kullanıcı tarafından sağlanan veri, her asenkron işlemi benzersiz şekilde tanımlamak için kullanılır. |

### ReturnValue

Başlatılan asenkron işlemi temsil eden bir [IAsyncResult](../../../system/iasyncresult/) nesnesi.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
