---
title: "طريقة System::Net::FileWebRequest::BeginGetResponse"
linktitle: "BeginGetResponse"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::FileWebRequest::BeginGetResponse. تبدأ طلبًا غير متزامن للموارد في C++."
type: docs
weight: 400
url: /ar/cpp/system.net/filewebrequest/begingetresponse/
---
## FileWebRequest::BeginGetResponse method


يبدأ طلبًا غير متزامنًا للمورد.

```cpp
System::SharedPtr<IAsyncResult> System::Net::FileWebRequest::BeginGetResponse(AsyncCallback callback, System::SharedPtr<Object> state) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دالة رد الاتصال | AsyncCallback | دالة رد نداء تُستدعى عند اكتمال العملية. |
| الحالة | System::SharedPtr\<Object\> | بيانات يقدمها المستخدم تُستخدم لتحديد كل عملية غير متزامنة بشكل فريد. |

### ReturnValue

كائن [IAsyncResult](../../../system/iasyncresult/) يمثل العملية غير المتزامنة التي تم بدءها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [FileWebRequest](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
