---
title: "System::ObjectExt::Coalesce 方法"
linktitle: "Coalesce"
second_title: "Aspose.Font 适用于 C++"
description: "System::ObjectExt::Coalesce 方法。在 C++ 中为可空类型实现 ''??'' 运算符的翻译。"
type: docs
weight: 500
url: /zh/cpp/system/objectext/coalesce/
---
## ObjectExt::Coalesce(System::Nullable\<T0\>, T1) method


针对可空类型的 '??' 运算符翻译实现。

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::Coalesce(System::Nullable<T0> value, T1 func)
```


| 参数 | 描述 |
| --- | --- |
| T0 | 左侧值类型。 |
| T1 | 封装 RHS 表达式的 lambda 的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | System::Nullable\<T0\> | 左侧值。 |
| func | T1 | 右侧表达式。 |

### ReturnValue

如果左侧值不为 null，则返回左侧值；否则计算右侧表达式并返回结果。

## 另请参阅

* Class [Nullable](../../nullable/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Coalesce(T0, T1) method


针对非可空类型的 '??' 运算符翻译实现。

```cpp
template<typename T0,typename T1> static auto System::ObjectExt::Coalesce(T0 value, T1 func)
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

如果左侧值不为 null，则返回左侧值；否则计算右侧表达式并返回结果。

## 另请参阅

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
