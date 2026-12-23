---
title: "System::Xml::XmlWriter::WriteDocType 方法"
linktitle: "WriteDocType"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::XmlWriter::WriteDocType 方法。 当在派生类中重写时，写出带有指定名称和可选属性的 DOCTYPE 声明（在 C++ 中）。"
type: docs
weight: 1700
url: /zh/cpp/system.xml/xmlwriter/writedoctype/
---
## XmlWriter::WriteDocType method


在派生类中重写时，使用指定的名称和可选属性写出 DOCTYPE 声明。

```cpp
virtual void System::Xml::XmlWriter::WriteDocType(const String &name, const String &pubid, const String &sysid, const String &subset)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | const String\& | DOCTYPE 的名称。此名称必须非空。 |
| pubid | const String\& | 如果非空，它还会写入 PUBLIC \"pubid\" \"sysid\"，其中 **pubid** 和 **sysid** 将被给定参数的值替换。 |
| sysid | const String\& | 如果 **pubid** 为 **nullptr** 且 **sysid** 为非空，则写入 SYSTEM "sysid"，其中 **sysid** 将被此参数的值替换。 |
| subset | const String\& | 如果非空，它会写入 [subset]，其中 subset 将被此参数的值替换。 |

## 另请参阅

* Class [String](../../../system/string/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
