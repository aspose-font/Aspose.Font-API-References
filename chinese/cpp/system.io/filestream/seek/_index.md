---
title: "System::IO::FileStream::Seek method"
linktitle: "Seek"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::FileStream::Seek 方法。设置当前对象在 C++ 中表示的流的位置。"
type: docs
weight: 1600
url: /zh/cpp/system.io/filestream/seek/
---
## FileStream::Seek method


设置当前对象表示的流的位置。

```cpp
int64_t System::IO::FileStream::Seek(int64_t offset, SeekOrigin origin) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| offset | int64_t | 相对于 **origin** 指定的位置的字节偏移量。 |
| origin | SeekOrigin | 指定计算偏移量的起始位置和方向。 |

### ReturnValue

流的新位置。

## 另请参阅

* Enum [SeekOrigin](../../seekorigin/)
* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
