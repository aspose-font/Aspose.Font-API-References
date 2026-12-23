---
title: "System::Data::DataRow::GetChildRows 方法"
linktitle: "GetChildRows"
second_title: "Aspose.Font 适用于 C++"
description: "System::Data::DataRow::GetChildRows 方法。获取通过指定关系被视为子行的行（C++）。"
type: docs
weight: 200
url: /zh/cpp/system.data/datarow/getchildrows/
---
## DataRow::GetChildRows method


获取通过指定关系被视为子级的行。

```cpp
System::ArrayPtr<System::SharedPtr<System::Data::DataRow>> System::Data::DataRow::GetChildRows(const System::SharedPtr<System::Data::DataRelation> &relation)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 关系 | const System::SharedPtr\<System::Data::DataRelation\>\& | 用于指定父行-子行关系的关系对象。 |

### ReturnValue

[Array](../../../system/array/) of child rows retreived.

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DataRow](../)
* Class [DataRelation](../../datarelation/)
* Class [DataRow](../)
* Namespace [System::Data](../../)
* Library [Aspose.Font for C++](../../../)
