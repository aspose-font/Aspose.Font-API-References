---
title: "طريقة System::Net::Dns::EndResolve"
linktitle: "EndResolve"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::Dns::EndResolve. تنتظر حتى تكتمل العملية غير المتزامنة المحددة لإنشاء مثيل جديد من الفئة IPHostEntry-class في C++."
type: docs
weight: 800
url: /ar/cpp/system.net/dns/endresolve/
---
## Dns::EndResolve method


ينتظر حتى تكتمل العملية غير المتزامنة المحددة لإنشاء نسخة من فئة IPHostEntry.

```cpp
static System::SharedPtr<IPHostEntry> System::Net::Dns::EndResolve(System::SharedPtr<IAsyncResult> asyncResult)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| asyncResult | System::SharedPtr\<IAsyncResult\> | كائن [IAsyncResult](../../../system/iasyncresult/) يمثل عملية غير متزامنة. |

### ReturnValue

مثيل جديد من فئة IPHostEntry.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPHostEntry](../../iphostentry/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
