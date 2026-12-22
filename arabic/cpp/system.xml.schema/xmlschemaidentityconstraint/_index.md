---
title: "System::Xml::Schema::XmlSchemaIdentityConstraint class"
linktitle: "XmlSchemaIdentityConstraint"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaIdentityConstraint class. فئة للقيود الهوية: العناصر key و keyref و unique في C++."
type: docs
weight: 3400
url: /ar/cpp/system.xml.schema/xmlschemaidentityconstraint/
---
## XmlSchemaIdentityConstraint class


فئة لقيود الهوية: عناصر **key** و **keyref** و **unique**.

```cpp
class XmlSchemaIdentityConstraint : public System::Xml::Schema::XmlSchemaAnnotated
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Fields](./get_fields/)() | يرجع مجموعة الحقول التي تُطبق كأطفال لمحدد التعبير في لغة مسار XML ([XPath](../../system.xml.xpath/)). |
| [get_Name](./get_name/)() | يرجع اسم قيد الهوية. |
| [get_QualifiedName](./get_qualifiedname/)() | يرجع الاسم المؤهل لقيد الهوية، الذي يحمل تفسير ما بعد التجميع لقيمة **QualifiedName**. |
| [get_Selector](./get_selector/)() | يرجع عنصر **selector** لتعبير [XPath](../../system.xml.xpath/). |
| [set_Name](./set_name/)(const String\&) | يضبط اسم قيد الهوية. |
| [set_Selector](./set_selector/)(const SharedPtr\<XmlSchemaXPath\>\&) | يضبط عنصر **selector** لتعبير [XPath](../../system.xml.xpath/). |
| [XmlSchemaIdentityConstraint](./xmlschemaidentityconstraint/)() | ينشئ مثيلاً جديداً من الفئة [XmlSchemaIdentityConstraint](./). |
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
