---
title: "فئة System::Xml::Schema::XmlSchemaGroupRef"
linktitle: "XmlSchemaGroupRef"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::Schema::XmlSchemaGroupRef. تمثل عنصر group مع الخاصية ref من مخطط XML كما حددته مجموعة الويب العالمية (W3C). تُستخدم هذه الفئة داخل الأنواع المركبة التي تشير إلى group معرف على مستوى schema في C++."
type: docs
weight: 3300
url: /ar/cpp/system.xml.schema/xmlschemagroupref/
---
## XmlSchemaGroupRef class


تمثل عنصر **group** مع الخاصية **ref** من XML [Schema](../) كما حددتها مجموعة الويب العالمية (W3C). تُستخدم هذه الفئة داخل الأنواع المركبة التي تشير إلى **group** معرف على مستوى **schema**.

```cpp
class XmlSchemaGroupRef : public System::Xml::Schema::XmlSchemaParticle
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Particle](./get_particle/)() | يرجع أحد الفئات [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaAll](../xmlschemaall/)، أو [XmlSchemaSequence](../xmlschemasequence/)، والتي تحتفظ بتفسير ما بعد التجميع لقيمة **Particle**. |
| [get_RefName](./get_refname/)() | يرجع اسم مجموعة معرفة في هذا schema (أو مخطط آخر يشير إليه النطاق المحدد). |
| [set_RefName](./set_refname/)(const SharedPtr\<XmlQualifiedName\>\&) | يضبط اسم مجموعة معرفة في هذا schema (أو مخطط آخر يشير إليه النطاق المحدد). |
| [XmlSchemaGroupRef](./xmlschemagroupref/)() | ينشئ مثيلاً جديداً للفئة [XmlSchemaGroupRef](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaParticle](../xmlschemaparticle/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
