---
title: "System::DynamicCastArray 方法"
linktitle: "动态转换数组"
second_title: "Aspose.Font 适用于 C++"
description: "System::DynamicCastArray 方法。执行在 C++ 中将指定数组的元素转换为不同类型的操作。"
type: docs
weight: 19500
url: /zh/cpp/system/dynamiccastarray/
---
## System::DynamicCastArray method


将指定数组的元素转换为不同类型。

```cpp
template<class To,class From> SharedPtr<Array<To>> System::DynamicCastArray(const SharedPtr<Array<From>> &from)
```


| 参数 | 描述 |
| --- | --- |
| To | 要将指定数组的元素转换成的类型 |
| From | 要转换的数组元素的元素类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 来自 | const SharedPtr\<Array\<From\>\>\& | 指向包含待转换元素的数组的共享指针 |

### ReturnValue

指向新数组的指针，该数组包含与 **from** 元素等价的 **To** 类型元素

## Deprecated
为向后兼容而添加。请改用 ExplicitCast。

## 另请参阅

* Typedef [SharedPtr](../sharedptr/)
* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
