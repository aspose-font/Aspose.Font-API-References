---
title: "System::IO::StreamReader::Read 方法"
linktitle: "读取"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::StreamReader::Read 方法。 在 C++ 中从流中读取单个字符。"
type: docs
weight: 900
url: /zh/cpp/system.io/streamreader/read/
---
## StreamReader::Read() method


从流中读取单个字符。

```cpp
virtual int System::IO::StreamReader::Read() override
```


### ReturnValue

读取使用 UTF-16 编码的字符；如果读取的字符在 UTF-16 中由两个代码点表示，则仅返回高位代理项。

## 另请参阅

* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::Read(ArrayPtr\<char_t\>, int, int) method


从流中读取指定数量的字符，将其转换为 UTF-16 编码，并将生成的 UTF-16 字符写入指定字符数组，从指定位置开始。

```cpp
virtual int System::IO::StreamReader::Read(ArrayPtr<char_t> buffer, int index, int count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | ArrayPtr\<char_t\> | System::IO::FileSystemInfo::get_CreationTimeUtc 方法。返回当前对象所表示实体的创建时间（UTC），在 C++ 中。 |
| 索引 | int | 在 **buffer** 中的基于 0 的索引，表示写入的起始位置 |
| count | int | 要从流中读取的字符数 |

### ReturnValue

System::IO::FileSystemInfo::set_LastAccessTimeUtc 方法

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
