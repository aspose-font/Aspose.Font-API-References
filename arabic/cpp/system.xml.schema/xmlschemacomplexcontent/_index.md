---
title: "System::Xml::Schema::XmlSchemaComplexContent فئة"
linktitle: "XmlSchemaComplexContent"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaComplexContent فئة. تمثّل عنصر **complexContent** من XML Schema كما هو محدد من قبل الاتحاد العالمي للويب (W3C). تمثّل هذه الفئة نموذج المحتوى المعقّد للأنواع المعقّدة. تحتوي على امتدادات أو قيود على نوع معقّد يحتوي إما على عناصر فقط أو محتوى مختلط في C++."
type: docs
weight: 1800
url: /ar/cpp/system.xml.schema/xmlschemacomplexcontent/
---
## XmlSchemaComplexContent class


يمثّل عنصر **complexContent** من XML [Schema](../) كما هو محدد من قبل World Wide [Web](../../system.web/) Consortium (W3C). تمثّل هذه الفئة نموذج المحتوى المعقّد للأنواع المعقّدة. تحتوي على امتدادات أو قيود على نوع معقّد يحتوي إما على عناصر فقط أو محتوى مختلط.

```cpp
class XmlSchemaComplexContent : public System::Xml::Schema::XmlSchemaContentModel
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Content](./get_content/)() override | يرجع المحتوى. |
| [get_IsMixed](./get_ismixed/)() | يرجع معلومات تحدد ما إذا كان النوع يمتلك نموذج محتوى مختلط. |
| [set_Content](./set_content/)(SharedPtr\<XmlSchemaContent\>) override | يعيّن المحتوى. |
| [set_IsMixed](./set_ismixed/)(bool) | يعيّن معلومات تحدد ما إذا كان النوع يمتلك نموذج محتوى مختلط. |
| [XmlSchemaComplexContent](./xmlschemacomplexcontent/)() | يُنشئ مثلاً جديداً من فئة [XmlSchemaComplexContent](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaContentModel](../xmlschemacontentmodel/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
