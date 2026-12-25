---
title: "System::Xml::Schema::XmlSchemaSequence فئة"
linktitle: "XmlSchemaSequence"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaSequence فئة. تمثل عنصر **sequence** (المكوّن) من مخطط XML كما هو محدد من قبل World Wide Web Consortium (W3C). يتطلب **sequence** ظهور العناصر في المجموعة بالتسلسل المحدد داخل العنصر الحاوي في C++."
type: docs
weight: 5700
url: /ar/cpp/system.xml.schema/xmlschemasequence/
---
## XmlSchemaSequence class


تمثل عنصر **sequence** (المكوّن) من XML [Schema](../) كما هو محدد من قبل World Wide [Web](../../system.web/) Consortium (W3C). يتطلب **sequence** ظهور العناصر في المجموعة بالتسلسل المحدد داخل العنصر الحاوي.

```cpp
class XmlSchemaSequence : public System::Xml::Schema::XmlSchemaGroupBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Items](./get_items/)() override | العناصر الموجودة داخل المُركّب. مجموعة من [XmlSchemaElement](../xmlschemaelement/)، [XmlSchemaGroupRef](../xmlschemagroupref/)، [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaSequence](./) أو [XmlSchemaAny](../xmlschemaany/). |
| [XmlSchemaSequence](./xmlschemasequence/)() | ينشئ مثلاً جديداً من الفئة [XmlSchemaSequence](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaGroupBase](../xmlschemagroupbase/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
