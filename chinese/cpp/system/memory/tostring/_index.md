---
title: "System::Memory::ToString 方法"
linktitle: "ToString"
second_title: "Aspose.Font 适用于 C++"
description: "System::Memory::ToString 方法。将普通内存转换为 C++ 中的字符串表示。"
type: docs
weight: 500
url: /zh/cpp/system/memory/tostring/
---
## Memory::ToString() const method


将普通内存转换为字符串表示形式。

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

表示该内存的字符串。

## 另请参阅

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


将字符内存转换为字符串表示。

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

表示该内存的字符串。

## 另请参阅

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
