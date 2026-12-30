---
title: "System::Xml::Schema::XmlSchemaFacet class"
linktitle: "XmlSchemaFacet"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaFacet class. فئة أساسية لجميع الواجهات التي تُستخدم عندما يتم اشتقاق الأنواع البسيطة عن طريق القيد في C++."
type: docs
weight: 2900
url: /ar/cpp/system.xml.schema/xmlschemafacet/
---
## XmlSchemaFacet class


فئة أساسية لجميع الجوانب التي تُستخدم عندما يتم اشتقاق الأنواع البسيطة بالقيود.

```cpp
class XmlSchemaFacet : public System::Xml::Schema::XmlSchemaAnnotated
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_IsFixed](./get_isfixed/)() | يرجع معلومات تشير إلى أن هذه الواجهة ثابتة. |
| [get_Value](./get_value/)() | يرجع السمة **value** للواجهة. |
| virtual [set_IsFixed](./set_isfixed/)(bool) | يضبط معلومات تشير إلى أن هذه الواجهة ثابتة. |
| [set_Value](./set_value/)(const String\&) | يضبط السمة **value** للواجهة. |
| [XmlSchemaFacet](./xmlschemafacet/)() | يُنشئ مثيلاً جديدًا من الفئة [XmlSchemaFacet](./). |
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
