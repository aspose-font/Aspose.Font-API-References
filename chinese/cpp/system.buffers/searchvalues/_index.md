---
title: "System::Buffers::SearchValues 类"
linktitle: "SearchValues"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::SearchValues 类。提供一个不可变、只读的值集合，针对高效搜索进行优化。值存储在哈希集合中，因此 Contains() 在 C++ 中执行平均 O(1) 查找。"
type: docs
weight: 900
url: /zh/cpp/system.buffers/searchvalues/
---
## SearchValues class


提供一个不可变、只读的值集合，针对高效搜索进行优化。值存储在哈希集合中，因此 [Contains()](./contains/) 执行平均 O(1) 查找。

```cpp
template<typename T>class SearchValues : public System::Object
```


| 参数 | 描述 |
| --- | --- |
| T | 要搜索的值的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Contains](./contains/)(T) const | 确定指定的值是否包含在集合中。 |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | 从指定的值集合创建一个 [SearchValues](./) 实例。 |
| [SearchValues](./searchvalues/)() | 构造一个空的 [SearchValues](./) 实例。 |

## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
