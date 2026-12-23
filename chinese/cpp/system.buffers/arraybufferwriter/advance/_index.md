---
title: "System::Buffers::ArrayBufferWriter::Advance 方法"
linktitle: "Advance"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayBufferWriter::Advance 方法。通知写入器已向输出 Span/Memory 写入了 count 数量的数据（C++）。"
type: docs
weight: 200
url: /zh/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


通知写入器已向输出 Span/Memory 写入 **count** 量的数据。

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| count | int32_t | 已写入元素的数量。 |
## 备注



在调用 Advance 后必须请求新的缓冲区以继续写入更多数据，且不能写入先前获取的缓冲区。

## 另请参阅

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
