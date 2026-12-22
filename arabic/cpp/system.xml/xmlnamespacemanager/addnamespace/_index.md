---
title: "طريقة System::Xml::XmlNamespaceManager::AddNamespace"
linktitle: "AddNamespace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNamespaceManager::AddNamespace. تضيف المساحة الاسمية المحددة إلى المجموعة في C++."
type: docs
weight: 200
url: /ar/cpp/system.xml/xmlnamespacemanager/addnamespace/
---
## XmlNamespaceManager::AddNamespace method


يضيف مساحة الاسم المحددة إلى المجموعة.

```cpp
virtual void System::Xml::XmlNamespaceManager::AddNamespace(String prefix, String uri)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prefix | String | البادئة التي يجب ربطها بالمساحة الاسمية التي يتم إضافتها. استخدم [String::Empty](../../../system/string/empty/) لإضافة مساحة اسمية افتراضية. إذا كان سيتم استخدام [XmlNamespaceManager](../) لحل المساحات الاسمية في تعبير لغة مسار XML ([XPath](../../../system.xml.xpath/))، يجب تحديد بادئة. إذا كان تعبير [XPath](../../../system.xml.xpath/) لا يتضمن بادئة، يُفترض أن معرف URI للمساحة الاسمية هو المساحة الفارغة. لمزيد من المعلومات حول تعبيرات [XPath](../../../system.xml.xpath/) و[XmlNamespaceManager](../)، راجع طرق XmlNode::SelectNodes(String) وXPathExpression::SetContext(SharedPtr<XmlNamespaceManager>) methods. |
| uri | سلسلة | المجال لإضافته. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNamespaceManager](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
