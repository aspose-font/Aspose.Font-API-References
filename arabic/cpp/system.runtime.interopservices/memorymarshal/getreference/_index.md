---
title: "طريقة System::Runtime::InteropServices::MemoryMarshal::GetReference"
linktitle: "GetReference"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Runtime::InteropServices::MemoryMarshal::GetReference. يحصل على مرجع للعنصر الأول من النطاق القابل للقراءة فقط المحدد في C++."
type: docs
weight: 400
url: /ar/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


يحصل على مرجع للعنصر الأول من الـ span للقراءة فقط المحدد.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في النطاق القابل للقراءة فقط. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | النطاق القابل للقراءة فقط للوصول إليه. |

### ReturnValue

مرجع للعنصر الأول من النطاق القابل للقراءة فقط.

## انظر أيضًا

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


يحصل على مرجع للعنصر الأول من الـ span المحدد.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في النطاق. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const Span\<T\>\& | النطاق للوصول إليه. |

### ReturnValue

مرجع للعنصر الأول من النطاق.

## انظر أيضًا

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
