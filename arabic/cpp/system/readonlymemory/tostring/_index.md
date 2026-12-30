---
title: "طريقة System::ReadOnlyMemory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ReadOnlyMemory::ToString. تحول الذاكرة للقراءة فقط العادية إلى تمثيل نصي في C++."
type: docs
weight: 300
url: /ar/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


يحوّل ذاكرة القراءة فقط العادية إلى تمثيل نصي.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

سلسلة تمثل الذاكرة.

## انظر أيضًا

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


يحوّل ذاكرة القراءة فقط الخاصة بالحرف إلى تمثيل نصي.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

سلسلة تمثل الذاكرة.

## انظر أيضًا

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
