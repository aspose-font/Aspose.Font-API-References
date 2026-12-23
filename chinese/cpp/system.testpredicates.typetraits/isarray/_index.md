---
title: "System::TestPredicates::TypeTraits::IsArray typedef"
linktitle: "IsArray"
second_title: "Aspose.Font 适用于 C++"
description: "System::TestPredicates::TypeTraits::IsArray typedef。检查类型是否为 System::Array 的特化。如果是，则 value 成员被设为 true，否则在 C++ 中被设为 false。"
type: docs
weight: 500
url: /zh/cpp/system.testpredicates.typetraits/isarray/
---
## IsArray typedef


检查类型是否为 [System::Array](../../system/array/) 的特化。如果是，则 value 成员被设为 true，否则被设为 false。

```cpp
using System::TestPredicates::TypeTraits::IsArray = std::is_same<T, System::Array<typename T::ValueType>>
```


## 另请参阅

* Namespace [System::TestPredicates::TypeTraits](../)
* Library [Aspose.Font for C++](../../)
