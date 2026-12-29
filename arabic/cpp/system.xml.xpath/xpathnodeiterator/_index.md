---
title: "فئة System::Xml::XPath::XPathNodeIterator"
linktitle: "XPathNodeIterator"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XPath::XPathNodeIterator class. يوفر مكرراً لمجموعة مختارة من العقد في C++."
type: docs
weight: 600
url: /ar/cpp/system.xml.xpath/xpathnodeiterator/
---
## XPathNodeIterator class


يوفر مكرّرًا لمجموعة مختارة من العقد.

```cpp
class XPathNodeIterator : public System::Collections::Generic::IEnumerable<SharedPtr<System::Xml::XPath::XPathNavigator>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Clone](./clone/)() | عند تجاوزها في فئة مشتقة، تُعيد نسخة من هذا الكائن [XPathNodeIterator](./). |
| virtual [get_Count](./get_count/)() | يعيد فهرس العقدة الأخيرة في مجموعة العقد المختارة. |
| virtual [get_Current](./get_current/)() | عند تجاوزها في فئة مشتقة، يحصل على كائن [XPathNavigator](../xpathnavigator/) لهذا [XPathNodeIterator](./)، مع وضعه على عقدة السياق الحالية. |
| virtual [get_CurrentPosition](./get_currentposition/)() | عند تجاوزها في فئة مشتقة، يحصل على فهرس الموضع الحالي في مجموعة العقد المختارة. |
| [GetEnumerator](./getenumerator/)() override | يعيد كائن IEnumerator للتكرار عبر مجموعة العقد المختارة. |
| virtual [MoveNext](./movenext/)() | عند تجاوزها في فئة مشتقة، ينقل كائن [XPathNavigator](../xpathnavigator/) الذي تُعيده طريقة [XPathNodeIterator::get_Current](./get_current/) إلى العقدة التالية في مجموعة العقد المختارة. |
| [XPathNodeIterator](./xpathnodeiterator/)() | يُهيئ مثيلاً جديداً من فئة [XPathNodeIterator](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## انظر أيضًا

* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Xml::XPath](../)
* Library [Aspose.Font for C++](../../)
