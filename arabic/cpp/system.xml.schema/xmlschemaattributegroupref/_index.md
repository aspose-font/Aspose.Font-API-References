---
title: "فئة System::Xml::Schema::XmlSchemaAttributeGroupRef"
linktitle: "XmlSchemaAttributeGroupRef"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::Schema::XmlSchemaAttributeGroupRef. تمثّل عنصر attributeGroup مع الخاصية ref من مخطط XML كما هو محدد. AttributesGroupRef هو المرجع لـ attributeGroup، خاصية الاسم تحتوي على مجموعة السمات التي يتم الإشارة إليها في C++."
type: docs
weight: 1300
url: /ar/cpp/system.xml.schema/xmlschemaattributegroupref/
---
## XmlSchemaAttributeGroupRef class


تمثّل عنصر **attributeGroup** مع الخاصية **ref** من [Schema](../) XML كما هو محدد من قبل [World Wide Web Consortium (W3C)](https://go.microsoft.com/fwlink/?LinkId=49454). AttributesGroupRef هو المرجع لـ attributeGroup، خاصية الاسم تحتوي على مجموعة السمات التي يتم الإشارة إليها.

```cpp
class XmlSchemaAttributeGroupRef : public System::Xml::Schema::XmlSchemaAnnotated
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_RefName](./get_refname/)() | يعيد اسم عنصر **attributeGroup** المشار إليه. |
| [set_RefName](./set_refname/)(const SharedPtr\<XmlQualifiedName\>\&) | يضبط اسم عنصر **attributeGroup** المشار إليه. |
| [XmlSchemaAttributeGroupRef](./xmlschemaattributegroupref/)() | ينشئ مثلاً جديداً من فئة [XmlSchemaAttributeGroupRef](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaAnnotated](../xmlschemaannotated/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
