---
title: "System::Linq::Enumerable::Repeat 方法"
linktitle: "重复"
second_title: "Aspose.Font 适用于 C++"
description: "System::Linq::Enumerable::Repeat 方法。生成一个在 C++ 中包含单个重复值的序列。"
type: docs
weight: 300
url: /zh/cpp/system.linq/enumerable/repeat/
---
## Enumerable::Repeat method


生成包含单个重复值的序列。

```cpp
template<typename TResult> static SharedPtr<Collections::Generic::IEnumerable<TResult>> System::Linq::Enumerable::Repeat(const TResult &element, int32_t count)
```


| 参数 | 描述 |
| --- | --- |
| T | 结果序列中要重复的值的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| element | const TResult\& | 要重复的值。 |
| count | int32_t | 在生成的序列中重复该值的次数。 |

### ReturnValue

一个包含重复值的 [System::Collections::Generic::IEnumerable](../../../system.collections.generic/ienumerable/)。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../../../system.collections.generic/ienumerable/)
* Class [Enumerable](../)
* Namespace [System::Linq](../../)
* Library [Aspose.Font for C++](../../../)
