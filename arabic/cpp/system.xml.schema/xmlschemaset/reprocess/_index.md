---
title: "طريقة System::Xml::Schema::XmlSchemaSet::Reprocess"
linktitle: "إعادة المعالجة"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::Schema::XmlSchemaSet::Reprocess. تُعيد معالجة مخطط XML (XSD) موجود بالفعل في XmlSchemaSet في C++."
type: docs
weight: 1500
url: /ar/cpp/system.xml.schema/xmlschemaset/reprocess/
---
## XmlSchemaSet::Reprocess method


تُعيد معالجة مخطط XML [Schema](../../) (XSD) موجود بالفعل في [XmlSchemaSet](../).

```cpp
SharedPtr<XmlSchema> System::Xml::Schema::XmlSchemaSet::Reprocess(SharedPtr<XmlSchema> schema)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مخطط | SharedPtr\\<XmlSchema\\> | المخطط لإعادة معالجته. |

### ReturnValue

كائن [XmlSchema](../../xmlschema/) إذا كان المخطط مخططًا صالحًا. إذا لم يكن المخطط صالحًا وتم تحديد [ValidationEventHandler](../../validationeventhandler/)، تُرجَع **nullptr** ويتم رفع حدث التحقق المناسب. وإلا، يُرمى استثناء [XmlSchemaException](../../xmlschemaexception/).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
