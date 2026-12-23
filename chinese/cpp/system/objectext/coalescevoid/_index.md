---
title: "System::ObjectExt::CoalesceVoid 方法"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font 适用于 C++"
description: "System::ObjectExt::CoalesceVoid 方法。实现 ''??'' 运算符，以处理右侧返回 void（例如抛出异常）的情况，适用于 C++。"
type: docs
weight: 800
url: /zh/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


在右侧返回 void（例如抛出异常）的情况下的 '??' 运算符实现。

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| 参数 | 描述 |
| --- | --- |
| T0 | 左侧值类型。 |
| T1 | 封装 RHS 表达式的 lambda 的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | T0 | 左侧值。 |
| func | T1 | 右侧表达式。 |

### ReturnValue

当值为 nullptr 时执行 func 并返回该值。

## 另请参阅

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
