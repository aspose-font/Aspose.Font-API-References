---
title: "System::Xml::Schema::XmlSchemaSimpleContentRestriction class"
linktitle: "XmlSchemaSimpleContentRestriction"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaSimpleContentRestriction class. تمثل عنصر القيد للمحتوى البسيط من XML Schema كما هو محدد من قبل اتحاد الويب العالمي (W3C). يمكن استخدام هذه الفئة لاشتقاق الأنواع البسيطة عن طريق القيد. يمكن استخدام مثل هذه الاشتقاقات لتقييد نطاق القيم للعنصر إلى مجموعة فرعية من القيم المحددة في النوع البسيط الموروث في C++."
type: docs
weight: 6100
url: /ar/cpp/system.xml.schema/xmlschemasimplecontentrestriction/
---
## XmlSchemaSimpleContentRestriction class


تمثل عنصر **restriction** للمحتوى البسيط من XML [المخطط](../) كما هو محدد من قبل اتحاد [الويب](../../system.web/) العالمي (W3C). يمكن استخدام هذه الفئة لاشتقاق الأنواع البسيطة عن طريق القيد. يمكن استخدام مثل هذه الاشتقاقات لتقييد نطاق القيم للعنصر إلى مجموعة فرعية من القيم المحددة في النوع البسيط الموروث.

```cpp
class XmlSchemaSimpleContentRestriction : public System::Xml::Schema::XmlSchemaContent
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_AnyAttribute](./get_anyattribute/)() | يرجع [XmlSchemaAnyAttribute](../xmlschemaanyattribute/) لاستخدامه في قيمة السمة. |
| [get_Attributes](./get_attributes/)() | يرجع مجموعة [XmlSchemaAttribute](../xmlschemaattribute/) و[XmlSchemaAttributeGroupRef](../xmlschemaattributegroupref/) من السمات للنوع البسيط. |
| [get_BaseType](./get_basetype/)() | يرجع قيمة الأساس للنوع البسيط. |
| [get_BaseTypeName](./get_basetypename/)() | يرجع اسم نوع البيانات المدمج أو النوع البسيط الذي يتم اشتقاق هذا النوع منه. |
| [get_Facets](./get_facets/)() | يرجع [Xml](../../system.xml/)[المخطط](../) facet. |
| [set_AnyAttribute](./set_anyattribute/)(const SharedPtr\<XmlSchemaAnyAttribute\>\&) | يضبط [XmlSchemaAnyAttribute](../xmlschemaanyattribute/) لاستخدامه في قيمة السمة. |
| [set_BaseType](./set_basetype/)(const SharedPtr\<XmlSchemaSimpleType\>\&) | يضبط قيمة القاعدة للنوع البسيط. |
| [set_BaseTypeName](./set_basetypename/)(const SharedPtr\<XmlQualifiedName\>\&) | يضبط اسم نوع البيانات المدمج أو النوع البسيط الذي يُشتق منه هذا النوع. |
| [XmlSchemaSimpleContentRestriction](./xmlschemasimplecontentrestriction/)() | ينشئ مثيلاً جديداً من الفئة [XmlSchemaSimpleContentRestriction](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaContent](../xmlschemacontent/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
