---
title: "System::CastEnumeratorTo 方法"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font 适用于 C++"
description: "System::CastEnumeratorTo 方法。通过在 C++ 中显式转换源枚举器遍历的每个元素的类型来对枚举器执行类型转换。"
type: docs
weight: 17100
url: /zh/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


通过显式转换源枚举器遍历的每个元素的类型来对枚举器执行类型转换。

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| 参数 | 描述 |
| --- | --- |
| From | 要转换的枚举器的类型参数 |
| To | 结果枚举器的类型参数 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 枚举器 | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | 要转换的枚举器 |

## 另请参阅

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
