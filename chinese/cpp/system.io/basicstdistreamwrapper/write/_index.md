---
title: "System::IO::BasicSTDIStreamWrapper::Write 方法"
linktitle: "写入"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::BasicSTDIStreamWrapper::Write 方法。如果包装模式为二进制，则将指定字节数组的指定子范围写入流；否则，将指定字节数组的指定子范围转换为 char_type 类型，然后将结果写入流。此功能在 C++ 中不受支持！"
type: docs
weight: 700
url: /zh/cpp/system.io/basicstdistreamwrapper/write/
---
## BasicSTDIStreamWrapper::Write(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) method


如果包装模式为二进制，则将指定字节数组的指定子范围写入流；否则，将指定字节数组的指定子范围转换为 [char_type](../char_type/) 类型，然后将结果写入流。此功能不受支持！

```cpp
virtual void System::IO::BasicSTDIStreamWrapper<T, typename>::Write(const ArrayPtr<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | const ArrayPtr\<uint8_t\>\& | 包含要写入的字节的数组。 |
| offset | int32_t | 在 **buffer** 中子范围写入开始位置的 0 基索引。 |
| count | int32_t | 要写入的子范围中的元素数量。 |

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BasicSTDIStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BasicSTDIStreamWrapper::Write(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) method


将指定字节数组中的指定子范围字节写入流。

```cpp
virtual void System::IO::BasicSTDIStreamWrapper<T, typename>::Write(const System::Details::ArrayView<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | const System::Details::ArrayView\<uint8_t\>\& | 包含要写入的字节的数组视图 |
| offset | int32_t | 在 **buffer** 中子范围写入开始的元素的 0 基索引 |
| count | int32_t | 要写入的子范围中的元素数量 |

## 另请参阅

* Class [BasicSTDIStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
