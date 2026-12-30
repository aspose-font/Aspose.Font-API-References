---
title: "فئة System::Xml::XmlNodeChangedEventArgs"
linktitle: "XmlNodeChangedEventArgs"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::XmlNodeChangedEventArgs. توفر بيانات لأحداث XmlDocument::NodeChanged و XmlDocument::NodeChanging و XmlDocument::NodeInserted و XmlDocument::NodeInserting و XmlDocument::NodeRemoved و XmlDocument::NodeRemoving في C++."
type: docs
weight: 2600
url: /ar/cpp/system.xml/xmlnodechangedeventargs/
---
## XmlNodeChangedEventArgs class


توفر بيانات لأحداث [XmlDocument::NodeChanged](../xmldocument/nodechanged/)، [XmlDocument::NodeChanging](../xmldocument/nodechanging/)، [XmlDocument::NodeInserted](../xmldocument/nodeinserted/)، [XmlDocument::NodeInserting](../xmldocument/nodeinserting/)، [XmlDocument::NodeRemoved](../xmldocument/noderemoved/) و [XmlDocument::NodeRemoving](../xmldocument/noderemoving/).

```cpp
class XmlNodeChangedEventArgs : public System::EventArgs
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Action](./get_action/)() | يرجع قيمة تشير إلى نوع حدث تغيير العقدة الذي يحدث. |
| [get_NewParent](./get_newparent/)() | يرجع قيمة [XmlNode::get_ParentNode](../xmlnode/get_parentnode/) بعد إكمال العملية. |
| [get_NewValue](./get_newvalue/)() | يرجع القيمة الجديدة للعقدة. |
| [get_Node](./get_node/)() | يرجع الـ [XmlNode](../xmlnode/) الذي يتم إضافته أو إزالته أو تغييره. |
| [get_OldParent](./get_oldparent/)() | يرجع قيمة [XmlNode::get_ParentNode](../xmlnode/get_parentnode/) قبل بدء العملية. |
| [get_OldValue](./get_oldvalue/)() | يرجع القيمة الأصلية للعقدة. |
| [XmlNodeChangedEventArgs](./xmlnodechangedeventargs/)(const SharedPtr\<XmlNode\>\&, const SharedPtr\<XmlNode\>\&, const SharedPtr\<XmlNode\>\&, const String\&, const String\&, XmlNodeChangedAction) | ينشئ مثيلاً جديداً من الفئة [XmlNodeChangedEventArgs](./). |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | عضو ثابت يمثل مؤشرًا مشتركًا "فارغًا" لـ [EventArgs](../../system/eventargs/) (مؤشر فارغ). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [EventArgs](../../system/eventargs/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
