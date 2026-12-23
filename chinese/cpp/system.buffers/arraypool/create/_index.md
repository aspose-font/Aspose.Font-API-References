---
title: "System::Buffers::ArrayPool::Create 方法"
linktitle: "Create"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayPool::Create 方法。使用 C++ 中的自定义配置选项创建新的池实例。"
type: docs
weight: 400
url: /zh/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


使用自定义配置选项创建新的池实例。

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| maxArrayLength | int32_t | 可能被池化的数组的最大长度。 |
| maxArraysPerBucket | int32_t | 每个桶中保留的数组的最大数量。 |

### ReturnValue

具有指定配置的 [ArrayPool](../)。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
