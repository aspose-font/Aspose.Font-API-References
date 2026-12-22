---
title: "طريقة System::Xml::XmlReader::ReadElementContentAsObject"
linktitle: "ReadElementContentAsObject"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlReader::ReadElementContentAsObject method. يقرأ العنصر الحالي ويعيد المحتويات ككائن في C++."
type: docs
weight: 6200
url: /ar/cpp/system.xml/xmlreader/readelementcontentasobject/
---
## XmlReader::ReadElementContentAsObject() method


يقرأ العنصر الحالي ويعيد المحتويات كـ[Object](../../../system/object/).

```cpp
virtual SharedPtr<Object> System::Xml::XmlReader::ReadElementContentAsObject()
```


### ReturnValue

كائن معبأ من النوع الأنسب. تحدد قيمة [XmlReader::get_ValueType](../get_valuetype/) النوع المناسب. إذا كان المحتوى مكتوبًا كنوع قائمة، فإن هذه الطريقة تُعيد مصفوفة من الكائنات المعبأة من النوع المناسب.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementContentAsObject(String, String) method


يتحقق من أن الاسم المحلي المحدد وURI مساحة الاسم يطابقان ما لدى العنصر الحالي، ثم يقرأ العنصر الحالي ويعيد المحتويات كـ[Object](../../../system/object/).

```cpp
virtual SharedPtr<Object> System::Xml::XmlReader::ReadElementContentAsObject(String localName, String namespaceURI)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | سلسلة | الاسم المحلي للعنصر. |
| namespaceURI | سلسلة | معرف URI للمساحة الاسمية للعنصر. |

### ReturnValue

كائن معبأ من النوع الأنسب. تحدد قيمة [XmlReader::get_ValueType](../get_valuetype/) النوع المناسب. إذا كان المحتوى مكتوبًا كنوع قائمة، فإن هذه الطريقة تُعيد مصفوفة من الكائنات المعبأة من النوع المناسب.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
