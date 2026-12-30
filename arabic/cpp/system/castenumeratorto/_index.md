---
title: "طريقة System::CastEnumeratorTo"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::CastEnumeratorTo. تقوم بإجراء تحويل نوع للـ enumerator عن طريق تحويل نوع كل عنصر يت iterates over الـ enumerator المصدر صراحةً في C++."
type: docs
weight: 17100
url: /ar/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


تقوم بإجراء تحويل نوع للـ enumerator عن طريق تحويل نوع كل عنصر يت iterates over الـ enumerator المصدر صراحةً.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| معامل | الوصف |
| --- | --- |
| From | معامل النوع للـ enumerator المراد تحويله |
| إلى | معامل النوع للـ enumerator الناتج |

| معامل | نوع | الوصف |
| --- | --- | --- |
| enumerator | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | Enumerator للتحويل |

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
