---
title: "System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes method"
linktitle: "GetUnspecifiedDefaultAttributes"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes 方法。验证默认属性上的标识约束，并在元素上下文中使用 C++ 的 XmlSchemaValidator::ValidateAttribute 方法之前未验证的具有默认值的属性，使用 XmlSchemaAttribute 对象填充指定的 List。"
type: docs
weight: 900
url: /zh/cpp/system.xml.schema/xmlschemavalidator/getunspecifieddefaultattributes/
---
## XmlSchemaValidator::GetUnspecifiedDefaultAttributes method


验证默认属性上的标识约束，并使用 [XmlSchemaAttribute](../../xmlschemaattribute/) 对象填充指定的 List，以处理那些具有默认值且尚未通过 [XmlSchemaValidator::ValidateAttribute](../validateattribute/) 方法在元素上下文中验证的属性。

```cpp
void System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes(const SharedPtr<Collections::Generic::List<SharedPtr<Object>>> &defaultAttributes)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| defaultAttributes | const SharedPtr\<Collections::Generic::List\<SharedPtr\<Object\>\>\>\& | 用于填充 List 的 [XmlSchemaAttribute](../../xmlschemaattribute/) 对象，针对在元素上下文中验证时尚未遇到的任何属性。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [List](../../../system.collections.generic/list/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
