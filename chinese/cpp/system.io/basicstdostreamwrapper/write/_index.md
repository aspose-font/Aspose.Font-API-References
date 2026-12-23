---
title: "System::IO::BasicSTDOStreamWrapper::Write 方法"
linktitle: "写入"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::BasicSTDOStreamWrapper::Write 方法。若包装模式为二进制，则将指定字节数组中的指定子范围字节写入流；否则将指定字节数组中的指定子范围字节转换为 char_type 类型，并将结果写入流，在 C++ 中。"
type: docs
weight: 700
url: /zh/cpp/system.io/basicstdostreamwrapper/write/
---
## BasicSTDOStreamWrapper::Write(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) method


若包装模式为二进制，则将指定字节数组中的指定子范围字节写入流；否则将指定字节数组中的指定子范围字节转换为 [char_type](../char_type/) 类型，并将结果写入流。

```cpp
virtual void System::IO::BasicSTDOStreamWrapper<T, typename>::Write(const ArrayPtr<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | const ArrayPtr\<uint8_t\>\& | 包含要写入字节的数组 |
| offset | int32_t | 在 **buffer** 中子范围写入开始位置的 0 基索引 |
| count | int32_t | 要写入的子范围中的元素数量 |

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BasicSTDOStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BasicSTDOStreamWrapper::Write(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) method


将指定字节数组中的指定子范围字节写入流。

```cpp
virtual void System::IO::BasicSTDOStreamWrapper<T, typename>::Write(const System::Details::ArrayView<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | const System::Details::ArrayView\<uint8_t\>\& | 包含要写入的字节的数组视图 |
| offset | int32_t | 在 **buffer** 中子范围写入开始的元素的 0 基索引 |
| count | int32_t | 要写入的子范围中的元素数量 |

## 另请参阅

* Class [BasicSTDOStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
