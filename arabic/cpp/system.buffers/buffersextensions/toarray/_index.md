---
title: "طريقة System::Buffers::BuffersExtensions::ToArray"
linktitle: "ToArray"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::BuffersExtensions::ToArray. تنسخ عناصر ReadOnlySequence المعطاة إلى مصفوفة مُخصصة حديثًا في C++."
type: docs
weight: 200
url: /ar/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


ينسخ عناصر [ReadOnlySequence](../../readonlysequence/) المعطاة إلى مصفوفة مخصصة حديثًا.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| تسلسل | const ReadOnlySequence\<T\>\& | التسلسل الذي تُنسخ عناصره. |

### ReturnValue

مصفوفة جديدة تحتوي على نسخة من العناصر في التسلسل.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
