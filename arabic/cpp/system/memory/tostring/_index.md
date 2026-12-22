---
title: "طريقة System::Memory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Memory::ToString. يحول الذاكرة العادية إلى تمثيل نصي في C++."
type: docs
weight: 500
url: /ar/cpp/system/memory/tostring/
---
## Memory::ToString() const method


يحوّل الذاكرة العادية إلى تمثيل نصي.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

سلسلة تمثل الذاكرة.

## انظر أيضًا

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


يحوّل ذاكرة الأحرف إلى تمثيل نصي.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

سلسلة تمثل الذاكرة.

## انظر أيضًا

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
