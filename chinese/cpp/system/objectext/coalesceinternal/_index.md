---
title: "System::ObjectExt::CoalesceInternal 方法"
linktitle: "CoalesceInternal"
second_title: "Aspose.Font 适用于 C++"
description: "System::ObjectExt::CoalesceInternal 方法。在 C++ 中为非可空类型实现 ''??'' 运算符的翻译。针对 RT2 可转换为 RT1 的情况提供重载。"
type: docs
weight: 700
url: /zh/cpp/system/objectext/coalesceinternal/
---
## ObjectExt::CoalesceInternal method


针对非可空类型的 '??' 运算符翻译实现。重载用于 RT2 可转换为 RT1 的情况。

```cpp
template<typename RT1,typename RT2,typename F> static std::conditional<std::is_convertible<RT2, RT1>::value, RT1, RT2>::type System::ObjectExt::CoalesceInternal(RT1 value, F func)
```


| 参数 | 描述 |
| --- | --- |
| T0 | 左侧值类型。 |
| T1 | 封装 RHS 表达式的 lambda 的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | RT1 | 左侧值。 |
| func | F | 右侧表达式。 |

### ReturnValue

如果左侧值不为 null，则返回左侧值；否则计算右侧表达式并返回结果。

## 另请参阅

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
