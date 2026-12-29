---
title: "System::Xml::Schema::XmlSchemaSet::Contains طريقة"
linktitle: "Contains"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaSet::Contains طريقة. يوضح ما إذا كان كائن XmlSchema المحدد لتعريف لغة مخطط XML (XSD) موجودًا في XmlSchemaSet في C++."
type: docs
weight: 400
url: /ar/cpp/system.xml.schema/xmlschemaset/contains/
---
## XmlSchemaSet::Contains(const SharedPtr\<XmlSchema\>\&) method


يوضح ما إذا كان كائن [XmlSchema](../../xmlschema/) المحدد لتعريف لغة [Schema](../../) XML (XSD) موجودًا في [XmlSchemaSet](../).

```cpp
bool System::Xml::Schema::XmlSchemaSet::Contains(const SharedPtr<XmlSchema> &schema)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| schema | const SharedPtr\<XmlSchema\>\& | الكائن [XmlSchema](../../xmlschema/). |

### ReturnValue

**true** if the [XmlSchema](../../xmlschema/) object is in the [XmlSchemaSet](../); otherwise, **false**.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaSet::Contains(String) method


يوضح ما إذا كان مخطط XML [Schema](../../) تعريف لغة (XSD) مع مساحة الاسم الهدف المحددة URI موجودًا في [XmlSchemaSet](../).

```cpp
bool System::Xml::Schema::XmlSchemaSet::Contains(String targetNamespace)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| targetNamespace | سلسلة | خاصية **targetNamespace** للمخطط. |

### ReturnValue

**true** if a schema with the specified target namespace URI is in the [XmlSchemaSet](../); otherwise, **false**.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
