---
title: "طريقة System::Net::Sockets::NetworkStream::BeginRead"
linktitle: "BeginRead"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::Sockets::NetworkStream::BeginRead. تبدأ عملية قراءة غير متزامنة في C++."
type: docs
weight: 300
url: /ar/cpp/system.net.sockets/networkstream/beginread/
---
## NetworkStream::BeginRead method


يبدأ عملية قراءة غير متزامنة.

```cpp
System::SharedPtr<IAsyncResult> System::Net::Sockets::NetworkStream::BeginRead(System::ArrayPtr<uint8_t> buffer, int32_t offset, int32_t size, AsyncCallback callback, System::SharedPtr<Object> state) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | System::ArrayPtr\<uint8_t\> | مصفوفة البايت حيث سيتم كتابة البايتات المقروءة. |
| الإزاحة | int32_t | الإزاحة بالبايت في المصفوفة المحددة. |
| الحجم | int32_t | عدد البايتات التي سيتم قراءتها. |
| دالة رد الاتصال | AsyncCallback | دالة رد نداء تُستدعى عند اكتمال العملية. |
| الحالة | System::SharedPtr\<Object\> | البيانات التي يوفرها المستخدم وتُستخدم لتحديد كل عملية قراءة غير متزامنة بشكل فريد. |

### ReturnValue

كائن [IAsyncResult](../../../system/iasyncresult/) يمثل عملية القراءة غير المتزامنة التي تم بدءها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [NetworkStream](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
