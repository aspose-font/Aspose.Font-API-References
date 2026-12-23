---
title: "System::ReadOnlyMemory::ToString 方法"
linktitle: "ToString"
second_title: "Aspose.Font 适用于 C++"
description: "System::ReadOnlyMemory::ToString 方法。将普通只读内存转换为 C++ 中的字符串表示。"
type: docs
weight: 300
url: /zh/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


将普通只读内存转换为字符串表示。

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

表示该内存的字符串。

## 另请参阅

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


将字符只读内存转换为字符串表示。

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

表示该内存的字符串。

## 另请参阅

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
