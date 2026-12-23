---
title: "System::Buffers::ArrayPool 类"
linktitle: "ArrayPool"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayPool 类。提供一个线程安全的池，用于在 C++ 中复用受管数组实例（ArrayPtr<T>）。"
type: docs
weight: 200
url: /zh/cpp/system.buffers/arraypool/
---
## ArrayPool class


提供一个线程安全的池，用于复用受管数组实例（[ArrayPtr<T>](../../system/arrayptr/)）。

```cpp
template<typename T>class ArrayPool : public System::Object
```


| 参数 | 描述 |
| --- | --- |
| T | 池化数组持有的元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | 创建一个 [ArrayPool](./) 实例。 |
| static [Create](./create/)(int32_t, int32_t) | 使用自定义配置选项创建新的池实例。 |
| static [get_Shared](./get_shared/)() | 检索进程范围的共享池实例。该实例在首次访问时惰性创建，并使用默认选项进行配置。 |
| [Rent](./rent/)(int32_t) | 获取一个长度至少为 **minimumLength** 的缓冲区。 |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | 将先前租用的缓冲区返回到池中。 |

## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
