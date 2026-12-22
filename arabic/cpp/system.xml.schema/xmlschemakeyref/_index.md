---
title: "System::Xml::Schema::XmlSchemaKeyref فئة"
linktitle: "XmlSchemaKeyref"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaKeyref فئة. تمثل هذه الفئة عنصر keyref من XMLSchema كما هو محدد من قبل اتحاد الويب العالمي (W3C) في C++."
type: docs
weight: 4000
url: /ar/cpp/system.xml.schema/xmlschemakeyref/
---
## XmlSchemaKeyref class


هذه الفئة تمثل العنصر **keyref** من XMLSchema كما هو محدد من قبل اتحاد الويب [الويب](../../system.web/) (W3C).

```cpp
class XmlSchemaKeyref : public System::Xml::Schema::XmlSchemaIdentityConstraint
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Refer](./get_refer/)() | يعيد اسم المفتاح الذي يشير إليه هذا القيد في نوع بسيط أو مركب آخر. |
| [set_Refer](./set_refer/)(const SharedPtr\<XmlQualifiedName\>\&) | يضبط اسم المفتاح الذي يشير إليه هذا القيد في نوع بسيط أو مركب آخر. |
| [XmlSchemaKeyref](./xmlschemakeyref/)() | ينشئ مثيلًا جديدًا من الفئة [XmlSchemaKeyref](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaIdentityConstraint](../xmlschemaidentityconstraint/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
