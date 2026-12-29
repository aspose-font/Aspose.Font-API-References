---
title: "طريقة System::Array::ConstrainedCopy"
linktitle: "ConstrainedCopy"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Array::ConstrainedCopy. تنسخ نطاقًا من العناصر من System.Array بدءًا من المصدر المحدد في C++."
type: docs
weight: 4900
url: /ar/cpp/system/array/constrainedcopy/
---
## Array::ConstrainedCopy method


ينسخ نطاقًا من العناصر من [System.Array](../) بدءًا من المصدر المحدد.

```cpp
template<typename SrcType,typename DstType> static void System::Array<T>::ConstrainedCopy(const ArrayPtr<SrcType> &srcArray, int64_t srcIndex, const ArrayPtr<DstType> &dstArray, int64_t dstIndex, int64_t count)
```


| معامل | الوصف |
| --- | --- |
| SrcType | نوع العناصر في المصفوفة المصدر |
| DstType | نوع العناصر في المصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| srcArray | const ArrayPtr\<SrcType\>\& | المصفوفة المصدر |
| srcIndex | int64_t | [Index](../../index/) في مصفوفة المصدر التي تحدد بداية النطاق من العناصر التي سيتم نسخها |
| dstArray | const ArrayPtr\<DstType\>\& | مصفوفة الوجهة |
| dstIndex | int64_t | [Index](../../index/) في مصفوفة الوجهة لبدء إدراج العناصر المنسوخة عند |
| عدد | int64_t | عدد العناصر التي سيتم نسخها |
## ملاحظات


تنفيذ مؤقت خام بدون أي إلغاءات!
## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
