---
title: "System::Xml::Schema::XmlSchemaExternal فئة"
linktitle: "XmlSchemaExternal"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaExternal فئة. توفر معلومات حول المخطط المتضمن في C++."
type: docs
weight: 2800
url: /ar/cpp/system.xml.schema/xmlschemaexternal/
---
## XmlSchemaExternal class


يوفر معلومات حول المخطط المتضمن.

```cpp
class XmlSchemaExternal : public System::Xml::Schema::XmlSchemaObject
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Id](./get_id/)() | يعيد معرف السلسلة. |
| [get_Schema](./get_schema/)() | يعيد [XmlSchema](../xmlschema/) للمخطط المشار إليه. |
| [get_SchemaLocation](./get_schemalocation/)() | يعيد موقع معرف المورد الموحد (URI) للمخطط، والذي يخبر معالج المخطط بمكان وجود المخطط فعليًا. |
| [get_UnhandledAttributes](./get_unhandledattributes/)() | يعيد السمات المؤهلة، التي لا تنتمي إلى مساحة الاسم الهدف للمخطط. |
| [set_Id](./set_id/)(const String\&) | يضبط معرف السلسلة. |
| [set_Schema](./set_schema/)(const SharedPtr\<XmlSchema\>\&) | يضبط [XmlSchema](../xmlschema/) للمخطط المشار إليه. |
| [set_SchemaLocation](./set_schemalocation/)(const String\&) | يضبط موقع معرف المورد الموحد (URI) للمخطط، والذي يخبر معالج المخطط بمكان وجود المخطط فعليًا. |
| [set_UnhandledAttributes](./set_unhandledattributes/)(const ArrayPtr\<SharedPtr\<XmlAttribute\>\>\&) | يضبط السمات المؤهلة، التي لا تنتمي إلى مساحة الاسم الهدف للمخطط. |
| [XmlSchemaExternal](./xmlschemaexternal/)() | ينشئ مثيلاً جديدًا للفئة [XmlSchemaExternal](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaObject](../xmlschemaobject/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
