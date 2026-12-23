---
title: "System::Collections::Generic::ISet::IsProperSubsetOf 方法"
linktitle: "IsProperSubsetOf"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::ISet::IsProperSubsetOf 方法。检查当前集合是否是 C++ 中另一个容器的严格子集。"
type: docs
weight: 400
url: /zh/cpp/system.collections.generic/iset/ispropersubsetof/
---
## ISet::IsProperSubsetOf method


检查当前集合是否是另一个容器的严格子集。

```cpp
virtual bool System::Collections::Generic::ISet<T>::IsProperSubsetOf(IEnumerablePtr other)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | IEnumerablePtr | 要检查的上位集合。 |

### ReturnValue

如果当前集合的所有元素都存在于 **other** 中且 **other** 的元素数量多于当前集合，则为 true；否则为 false。

## 另请参阅

* Typedef [IEnumerablePtr](../ienumerableptr/)
* Class [ISet](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
