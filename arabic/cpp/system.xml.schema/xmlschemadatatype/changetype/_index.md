---
title: "طريقة System::Xml::Schema::XmlSchemaDatatype::ChangeType"
linktitle: "ChangeType"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::Schema::XmlSchemaDatatype::ChangeType. يحول القيمة المحددة، التي يكون نوعها أحد التمثيلات الصالحة لنوع مخطط XML الممثّل بواسطة XmlSchemaDatatype، إلى النوع الزمني المحدد في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml.schema/xmlschemadatatype/changetype/
---
## XmlSchemaDatatype::ChangeType(SharedPtr\<Object\>, const TypeInfo\&) method


يحول القيمة المحددة، التي يكون نوعها أحد التمثيلات الصالحة لنوع مخطط XML الممثّل بواسطة [XmlSchemaDatatype](../)، إلى النوع الزمني المحدد.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ChangeType(SharedPtr<Object> value, const TypeInfo &targetType)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | SharedPtr\<Object\> | قيمة الإدخال التي يجب تحويلها إلى النوع المحدد. |
| targetType | const TypeInfo\& | النوع الهدف لتحويل قيمة الإدخال إليه. |

### ReturnValue

قيمة الإدخال المحوّلة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaDatatype::ChangeType(SharedPtr\<Object\>, const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>) method


يحول القيمة المحددة، التي يكون نوعها أحد التمثيلات الصالحة لنوع مخطط XML الممثّل بواسطة [XmlSchemaDatatype](../)، إلى النوع الزمني المحدد باستخدام [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) إذا كان [XmlSchemaDatatype](../) يمثل النوع **xs:QName** أو نوعًا مشتقًا منه.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ChangeType(SharedPtr<Object> value, const TypeInfo &targetType, SharedPtr<IXmlNamespaceResolver> namespaceResolver)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | SharedPtr\<Object\> | قيمة الإدخال التي يجب تحويلها إلى النوع المحدد. |
| targetType | const TypeInfo\& | النوع الهدف لتحويل قيمة الإدخال إليه. |
| namespaceResolver | SharedPtr\<IXmlNamespaceResolver\> | مُعرّف [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) يُستخدم لحل بادئات النطاق. لا يُستَخدم إلا إذا كان [XmlSchemaDatatype](../) يمثل النوع **xs:QName** أو نوعًا مشتقًا منه. |

### ReturnValue

قيمة الإدخال المحوّلة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
