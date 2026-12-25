---
title: "System::Xml::Schema::XmlSchemaInclude class"
linktitle: "XmlSchemaInclude"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaInclude class. يمثل العنصر include من XML Schema كما هو محدد من قبل اتحاد الويب العالمي (W3C). تُستخدم هذه الفئة لتضمين التصريحات والتعريفات من مخطط خارجي. تصبح التصريحات والتعريفات المتضمنة متاحة بعد ذلك للمعالجة في المخطط الحاوي في C++."
type: docs
weight: 3600
url: /ar/cpp/system.xml.schema/xmlschemainclude/
---
## XmlSchemaInclude class


يمثل العنصر **include** من XML [Schema](../) كما هو محدد من قبل اتحاد الويب العالمي [Web](../../system.web/). تُستخدم هذه الفئة لتضمين التصريحات والتعريفات من مخطط خارجي. تصبح التصريحات والتعريفات المتضمنة متاحة بعد ذلك للمعالجة في المخطط الحاوي.

```cpp
class XmlSchemaInclude : public System::Xml::Schema::XmlSchemaExternal
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Annotation](./get_annotation/)() | يعيد قيمة **annotation**. |
| [set_Annotation](./set_annotation/)(const SharedPtr\<XmlSchemaAnnotation\>\&) | يضبط قيمة **annotation**. |
| [XmlSchemaInclude](./xmlschemainclude/)() | ينشئ مثيلاً جديداً من الفئة [XmlSchemaInclude](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaExternal](../xmlschemaexternal/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
