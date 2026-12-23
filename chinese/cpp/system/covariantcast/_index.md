---
title: "System::CovariantCast 方法"
linktitle: "CovariantCast"
second_title: "Aspose.Font 适用于 C++"
description: "System::CovariantCast 方法。执行从某个对象到其在 C++ 中实现的协变接口的协变转换。"
type: docs
weight: 17700
url: /zh/cpp/system/covariantcast/
---
## System::CovariantCast method


执行从某个对象到其实现的协变接口的协变转换。

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| 参数 | 描述 |
| --- | --- |
| From | 要进行转换的源接口类型。 |
| To | 要进行转换的目标接口类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| from | const From\& | [Object](../object/) 实现了要转换的 From 类型接口的对象。 |

### ReturnValue

实现 To 接口并在内部存储源对象的代理适配器

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
