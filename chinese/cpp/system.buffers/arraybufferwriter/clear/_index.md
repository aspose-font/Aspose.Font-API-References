---
title: "System::Buffers::ArrayBufferWriter::Clear 方法"
linktitle: "清除"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayBufferWriter::Clear 方法。清除在 C++ 中写入到底层缓冲区的数据。"
type: docs
weight: 300
url: /zh/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


清除写入到底层缓冲区的数据。

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## 备注



在尝试重新使用之前，必须重置或清除 [ArrayBufferWriter](../)。

ResetWrittenCount 方法更快，因为它仅将写入器的索引设为零，而 Clear 方法还会将底层缓冲区的内容清零。

## 另请参阅

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
