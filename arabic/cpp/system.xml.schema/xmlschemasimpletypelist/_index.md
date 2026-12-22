---
title: "System::Xml::Schema::XmlSchemaSimpleTypeList فئة"
linktitle: "XmlSchemaSimpleTypeList"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaSimpleTypeList فئة. تمثل عنصر القائمة من XML Schema كما حددته مجموعة الويب العالمية (W3C). يمكن استخدام هذه الفئة لتعريف عنصر **simpleType** كقائمة من القيم لنوع بيانات محدد في C++."
type: docs
weight: 6400
url: /ar/cpp/system.xml.schema/xmlschemasimpletypelist/
---
## XmlSchemaSimpleTypeList class


تمثل عنصر **list** من XML [Schema](../) كما حددته مجموعة الويب العالمية [Web](../../system.web/) (W3C). يمكن استخدام هذه الفئة لتعريف عنصر **simpleType** كقائمة من القيم لنوع بيانات محدد.

```cpp
class XmlSchemaSimpleTypeList : public System::Xml::Schema::XmlSchemaSimpleTypeContent
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_BaseItemType](./get_baseitemtype/)() | يعيد [XmlSchemaSimpleType](../xmlschemasimpletype/) الذي يمثل نوع عنصر **simpleType** بناءً على قيمتي [XmlSchemaSimpleTypeList::get_ItemType](./get_itemtype/) و[XmlSchemaSimpleTypeList::get_ItemTypeName](./get_itemtypename/) للنوع البسيط. |
| [get_ItemType](./get_itemtype/)() | يعيد عنصر **simpleType** المشتق من النوع المحدد بواسطة القيمة الأساسية. |
| [get_ItemTypeName](./get_itemtypename/)() | يعيد اسم نوع بيانات مدمج أو عنصر **simpleType** معرف في هذا المخطط (أو مخطط آخر مشار إليه بواسطة مساحة الاسم المحددة). |
| [set_BaseItemType](./set_baseitemtype/)(const SharedPtr\<XmlSchemaSimpleType\>\&) | يضبط [XmlSchemaSimpleType](../xmlschemasimpletype/) الذي يمثل نوع عنصر **simpleType** بناءً على قيمتي [XmlSchemaSimpleTypeList::get_ItemType](./get_itemtype/) و[XmlSchemaSimpleTypeList::get_ItemTypeName](./get_itemtypename/) للنوع البسيط. |
| [set_ItemType](./set_itemtype/)(const SharedPtr\<XmlSchemaSimpleType\>\&) | يضبط عنصر **simpleType** المشتق من النوع المحدد بواسطة القيمة الأساسية. |
| [set_ItemTypeName](./set_itemtypename/)(const SharedPtr\<XmlQualifiedName\>\&) | يضبط اسم نوع بيانات مدمج أو عنصر **simpleType** معرف في هذا المخطط (أو مخطط آخر مشار إليه بواسطة مساحة الاسم المحددة). |
| [XmlSchemaSimpleTypeList](./xmlschemasimpletypelist/)() | ينشئ مثيلًا جديدًا من الفئة [XmlSchemaSimpleTypeList](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaSimpleTypeContent](../xmlschemasimpletypecontent/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
