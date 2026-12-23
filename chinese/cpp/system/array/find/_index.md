---
title: "System::Array::Find 方法"
linktitle: "Find"
second_title: "Aspose.Font 适用于 C++"
description: "System::Array::Find 方法。搜索指定数组中满足指定谓词条件的第一个元素（C++）。"
type: docs
weight: 5300
url: /zh/cpp/system/array/find/
---
## Array::Find method


在指定的数组中搜索满足指定谓词条件的第一个元素。

```cpp
static T System::Array<T>::Find(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) 用于在其中搜索元素 |
| 匹配 | System::Predicate\<T\> | 一个谓词，用于定义匹配数组元素的条件 |

### ReturnValue

复制数组中满足谓词定义的条件的第一个元素；如果不存在，则返回类型 T 的默认值

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
