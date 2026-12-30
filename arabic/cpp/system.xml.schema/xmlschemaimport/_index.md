---
title: "System::Xml::Schema::XmlSchemaImport فئة"
linktitle: "XmlSchemaImport"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaImport فئة. تمثل عنصر الاستيراد من XML Schema كما حددت منظمة الويب العالمية (W3C). تُستخدم هذه الفئة لاستيراد مكونات المخطط من مخططات أخرى في C++."
type: docs
weight: 3500
url: /ar/cpp/system.xml.schema/xmlschemaimport/
---
## XmlSchemaImport class


تمثل عنصر **import** من XML [Schema](../) كما حددت منظمة الويب العالمية [Web](../../system.web/) (W3C). تُستخدم هذه الفئة لاستيراد مكونات المخطط من مخططات أخرى.

```cpp
class XmlSchemaImport : public System::Xml::Schema::XmlSchemaExternal
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Annotation](./get_annotation/)() | يعيد قيمة **annotation**. |
| [get_Namespace](./get_namespace/)() | يعيد مساحة الاسم الهدف للمخطط المستورد كمرجع معرف مورد موحد (URI). |
| [set_Annotation](./set_annotation/)(const SharedPtr\<XmlSchemaAnnotation\>\&) | يضبط قيمة **annotation**. |
| [set_Namespace](./set_namespace/)(const String\&) | يضبط مساحة الاسم الهدف للمخطط المستورد كمرجع معرف مورد موحد (URI). |
| [XmlSchemaImport](./xmlschemaimport/)() | ينشئ مثيلاً جديدًا للفئة [XmlSchemaImport](./). |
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
