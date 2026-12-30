---
title: "طريقة System::Net::Dns::BeginGetHostAddresses"
linktitle: "BeginGetHostAddresses"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Dns::BeginGetHostAddresses method. يبدأ عملية غير متزامنة لإنشاء نسخة جديدة من الفئة IPHostEntry باستخدام السلسلة المحددة التي تحتوي على اسم مضيف أو عنوان IP في C++."
type: docs
weight: 100
url: /ar/cpp/system.net/dns/begingethostaddresses/
---
## Dns::BeginGetHostAddresses method


يبدأ عملية غير متزامنة لإنشاء نسخة من IPHostEntry-class باستخدام السلسلة المحددة التي تحتوي على اسم مضيف أو عنوان IP.

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginGetHostAddresses(String hostNameOrAddress, AsyncCallback requestCallback, System::SharedPtr<Object> state)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| hostNameOrAddress | سلسلة | سلسلة تحتوي على اسم مضيف أو عنوان IP. |
| requestCallback | AsyncCallback | دالة رد نداء تُستدعى عند اكتمال العملية. |
| الحالة | System::SharedPtr\<Object\> | بيانات يقدمها المستخدم تُستخدم لتحديد كل عملية غير متزامنة بشكل فريد. |

### ReturnValue

كائن [IAsyncResult](../../../system/iasyncresult/) يمثل العملية غير المتزامنة التي تم بدءها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
