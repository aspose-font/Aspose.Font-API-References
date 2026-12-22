---
title: "طريقة System::Threading::ThreadPoolImpl::QueueUserWorkItem"
linktitle: "QueueUserWorkItem"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Threading::ThreadPoolImpl::QueueUserWorkItem. يضيف عنصر عمل إلى القائمة في C++."
type: docs
weight: 700
url: /ar/cpp/system.threading/threadpoolimpl/queueuserworkitem/
---
## ThreadPoolImpl::QueueUserWorkItem method


يضيف عنصر عمل إلى الطابور.

```cpp
bool System::Threading::ThreadPoolImpl::QueueUserWorkItem(WaitCallback callback, const System::SharedPtr<System::Object> &state)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دالة رد الاتصال | WaitCallback | دالة رد النداء للتنفيذ. |
| الحالة | const System::SharedPtr\<System::Object\>\& | معامل دالة رد النداء. |

### ReturnValue

دائمًا يعيد true.

## انظر أيضًا

* Typedef [WaitCallback](../../waitcallback/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [ThreadPoolImpl](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
