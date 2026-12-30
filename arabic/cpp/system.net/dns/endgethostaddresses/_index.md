---
title: "طريقة System::Net::Dns::EndGetHostAddresses"
linktitle: "EndGetHostAddresses"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::Dns::EndGetHostAddresses. ينتظر حتى تكتمل العملية غير المتزامنة المحددة لإنشاء نسخة جديدة من الفئة IPHostEntry في C++."
type: docs
weight: 500
url: /ar/cpp/system.net/dns/endgethostaddresses/
---
## Dns::EndGetHostAddresses method


ينتظر حتى تكتمل العملية غير المتزامنة المحددة لإنشاء نسخة من فئة IPHostEntry.

```cpp
static System::ArrayPtr<System::SharedPtr<IPAddress>> System::Net::Dns::EndGetHostAddresses(System::SharedPtr<IAsyncResult> asyncResult)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| asyncResult | System::SharedPtr\<IAsyncResult\> | كائن [IAsyncResult](../../../system/iasyncresult/) يمثل عملية غير متزامنة. |

### ReturnValue

مثيل جديد من فئة IPHostEntry.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPAddress](../../ipaddress/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
