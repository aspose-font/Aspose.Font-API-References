---
title: "System::Array::FindIndex 方法"
linktitle: "FindIndex"
second_title: "Aspose.Font 适用于 C++"
description: "System::Array::FindIndex 方法。搜索指定数组中满足指定谓词条件的第一个元素（C++）。"
type: docs
weight: 5500
url: /zh/cpp/system/array/findindex/
---
## Array::FindIndex method


在指定的数组中搜索满足指定谓词条件的第一个元素。

```cpp
static int System::Array<T>::FindIndex(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) 用于在其中搜索元素 |
| 匹配 | System::Predicate\<T\> | 一个谓词，用于定义匹配数组元素的条件 |

### ReturnValue

如果数组中有满足谓词定义条件的元素，则返回该元素的索引；否则返回 -1

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
