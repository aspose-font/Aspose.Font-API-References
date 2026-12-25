---
title: "System::Xml::Schema::XmlSchemaGroup فئة"
linktitle: "XmlSchemaGroup"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaGroup فئة. تمثّل عنصر group من مخطط XML كما حُدِّد من قبل اتحاد الويب العالمي (W3C). هذه الفئة تُعرّف المجموعات على مستوى schema التي يتم الإشارة إليها من الأنواع المركبة. إنها تُجَمِّع مجموعة من إعلانات العناصر بحيث يمكن دمجها كمجموعة في تعريفات الأنواع المركبة في C++."
type: docs
weight: 3100
url: /ar/cpp/system.xml.schema/xmlschemagroup/
---
## XmlSchemaGroup class


تمثّل عنصر **group** من XML [Schema](../) كما حُدِّد من قبل اتحاد ال[Web](../../system.web/) العالمي (W3C). هذه الفئة تُعرّف المجموعات على مستوى **schema** الذي يتم الإشارة إليه من الأنواع المركبة. إنها تُجَمِّع مجموعة من إعلانات العناصر بحيث يمكن دمجها كمجموعة في تعريفات الأنواع المركبة.

```cpp
class XmlSchemaGroup : public System::Xml::Schema::XmlSchemaAnnotated
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Name](./get_name/)() | تُرجِع اسم مجموعة المخطط. |
| [get_Particle](./get_particle/)() | تُرجِع أحد أصناف [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaAll](../xmlschemaall/) أو [XmlSchemaSequence](../xmlschemasequence/). |
| [get_QualifiedName](./get_qualifiedname/)() | تُرجِع الاسم المؤهل لمجموعة المخطط. |
| [set_Name](./set_name/)(const String\&) | يضبط اسم مجموعة المخطط. |
| [set_Particle](./set_particle/)(const SharedPtr\<XmlSchemaGroupBase\>\&) | يضبط أحد أصناف [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaAll](../xmlschemaall/) أو [XmlSchemaSequence](../xmlschemasequence/). |
| [XmlSchemaGroup](./xmlschemagroup/)() | يُنشئ مثيلًا جديدًا للفئة [XmlSchemaGroup](./). |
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
