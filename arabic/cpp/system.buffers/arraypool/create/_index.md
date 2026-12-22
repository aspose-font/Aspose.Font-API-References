---
title: "System::Buffers::ArrayPool::Create طريقة"
linktitle: "Create"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::ArrayPool::Create طريقة. تُنشئ نسخة جديدة من المجمّع مع خيارات تكوين مخصصة في C++."
type: docs
weight: 400
url: /ar/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


ينشئ مثلاً جديداً للمجموعة مع خيارات تكوين مخصصة.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| maxArrayLength | int32_t | الحد الأقصى لطول المصفوفة التي يمكن تجميعها. |
| maxArraysPerBucket | int32_t | الحد الأقصى لعدد المصفوفات المحتفظ بها في كل دلو. |

### ReturnValue

مجموعة [ArrayPool](../) بالمواصفات المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
