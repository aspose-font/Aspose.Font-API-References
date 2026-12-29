---
title: "الطريقة System::With"
linktitle: "With"
second_title: "Aspose.Font لـ C++"
description: "الطريقة System::With. تنسخ سجل المرجع وتطبق دالة التهيئة عليه في C++."
type: docs
weight: 42200
url: /ar/cpp/system/with/
---
## System::With(const SharedPtr\<T\>\&, const A\&) method


ينسخ سجل المرجع ويطبق دالة التهيئة عليه.

```cpp
template<typename T,typename A> SharedPtr<T> System::With(const SharedPtr<T> &record, const A &initializer)
```


| معامل | الوصف |
| --- | --- |
| T | نوع السجل للنسخ. |
| أ | نوع دالة التهيئة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| سجل | const SharedPtr\<T\>\& | مؤشر مشترك إلى الكائن المراد نسخه وتهيئته. |
| المُهيئ | const A\& | دالة التهيئة التي تُطبق على نسخة السجل. |

### ReturnValue

مؤشر مشترك إلى السجل المنسوخ.

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::With(const T\&, const A\&) method


ينسخ سجل البنية ويطبق دالة التهيئة عليه.

```cpp
template<typename T,typename A> T System::With(const T &record, const A &initializer)
```


| معامل | الوصف |
| --- | --- |
| T | نوع السجل للنسخ. |
| أ | نوع دالة التهيئة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| سجل | const T\& | السجل للنسخ والتهيئة. |
| المُهيئ | const A\& | تطبيق functor التهيئة على نسخة السجل. |

### ReturnValue

تم نسخ السجل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
