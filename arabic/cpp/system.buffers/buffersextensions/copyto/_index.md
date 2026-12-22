---
title: "طريقة System::Buffers::BuffersExtensions::CopyTo"
linktitle: "CopyTo"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::BuffersExtensions::CopyTo. تنسخ عناصر ReadOnlySequence المعطاة إلى المدى الوجهة في C++."
type: docs
weight: 100
url: /ar/cpp/system.buffers/buffersextensions/copyto/
---
## BuffersExtensions::CopyTo method


ينسخ عناصر [ReadOnlySequence](../../readonlysequence/) المعطاة إلى المدى الوجهة.

```cpp
template<typename T> static void System::Buffers::BuffersExtensions::CopyTo(const ReadOnlySequence<T> &source, Span<T> destination)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| المصدر | const ReadOnlySequence\<T\>\& | التسلسل الذي تُنسخ عناصره. |
| الوجهة | Span\<T\> | المدى الوجهة للتعبئة. |

## انظر أيضًا

* Class [ReadOnlySequence](../../readonlysequence/)
* Class [Span](../../../system/span/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
