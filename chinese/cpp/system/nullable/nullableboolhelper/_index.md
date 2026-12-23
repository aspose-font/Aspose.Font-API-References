---
title: "System::Nullable::NullableBoolHelper method"
linktitle: "NullableBoolHelper"
second_title: "Aspose.Font 适用于 C++"
description: "System::Nullable::NullableBoolHelper method。帮助函数，用于检查 this 和 other 是否均非 null，并在满足时调用 lambda。用于 C++ 中的 implementation.s。"
type: docs
weight: 800
url: /zh/cpp/system/nullable/nullableboolhelper/
---
## Nullable::NullableBoolHelper method


辅助函数，用于检查 this 和 **other** 是否均非 null，并在满足时调用 lambda。用于 implementation.s 中。

```cpp
template<typename T1> bool System::Nullable<T>::NullableBoolHelper(const T1 &other, const std::function<bool()> &f, bool default_if_both_are_null=false) const
```


| 参数 | 描述 |
| --- | --- |
| T1 | 其他可空类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | const T1\& | 用于比较的其他可空值。 |
| f | const std::function\<bool()>\& | 如果 **this** 和 **other** 都不是 null，则调用的 Lambda。 |
| default_if_both_are_null | bool | 如果两个值均为 null 时的返回值。 |

### ReturnValue

如果 **this** 或 **other** 任一为 null，则为 false；如果两者都为 null，则为 **default_if_both_are_null**；如果两者都不是 null，则为 **f** 调用的结果。

## 另请参阅

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
