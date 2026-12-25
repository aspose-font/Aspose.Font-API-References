---
title: "System::Xml::XmlReader::ReadToDescendant طريقة"
linktitle: "ReadToDescendant"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlReader::ReadToDescendant طريقة. يقوم بتحريك XmlReader إلى العنصر المتفرّع التالي بالاسم المحلي المحدد وURI مساحة الاسم في C++."
type: docs
weight: 7100
url: /ar/cpp/system.xml/xmlreader/readtodescendant/
---
## XmlReader::ReadToDescendant(String, String) method


يقوم بتحريك [XmlReader](../) إلى العنصر المتفرّع التالي بالاسم المحلي المحدد وURI مساحة الاسم.

```cpp
virtual bool System::Xml::XmlReader::ReadToDescendant(String localName, String namespaceURI)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | سلسلة | الاسم المحلي للعنصر الذي ترغب في الانتقال إليه. |
| namespaceURI | سلسلة | URI مساحة الاسم للعنصر الذي ترغب في الانتقال إليه. |

### ReturnValue

**true** if a matching descendant element is found; otherwise **false**. If a matching child element is not found, the [XmlReader](../) is positioned on the end tag ([XmlReader::get_NodeType](../get_nodetype/) value is [XmlNodeType::EndElement](../../xmlnodetype/)) of the element. If the [XmlReader](../) is not positioned on an element when [XmlReader::ReadToDescendant(String,String)](./) was called, this method returns **false** and the position of the [XmlReader](../) is not changed.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadToDescendant(String) method


يتقدم الـ [XmlReader](../) إلى العنصر المتفرع التالي بالاسم المؤهل المحدد.

```cpp
virtual bool System::Xml::XmlReader::ReadToDescendant(String name)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | الاسم المؤهل للعنصر الذي ترغب في الانتقال إليه. |

### ReturnValue

**true** if a matching descendant element is found; otherwise **false**. If a matching child element is not found, the [XmlReader](../) is positioned on the end tag ([XmlReader::get_NodeType](../get_nodetype/) value is [XmlNodeType::EndElement](../../xmlnodetype/)) of the element. If the [XmlReader](../) is not positioned on an element when [XmlReader::ReadToDescendant(String)](./) was called, this method returns **false** and the position of the [XmlReader](../) is not changed.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
