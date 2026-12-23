---
title: "System::Buffers::ArrayPool::Return 方法"
linktitle: "Return"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayPool::Return 方法。将先前租用的缓冲区返回到池中（C++）。"
type: docs
weight: 300
url: /zh/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


将先前租用的缓冲区返回到池中。

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | 先前从 [Rent()](../rent/) 获取的缓冲区。 |
| clearArray | bool | 如果为 true，则在池化之前清除缓冲区内容。 |
## 备注



长度不符合此池配置的数组（例如，通过 [Rent()](../rent/) 分配的、超出 m_maxArrayLength 的数组，或来自其他池的数组）不会被池化，而是通过引用计数 / [GC](../../../system/gc/) 机制直接释放。

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
