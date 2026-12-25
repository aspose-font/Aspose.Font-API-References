---
title: "System::Xml::Schema::XmlSchemaInfo فئة"
linktitle: "XmlSchemaInfo"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaInfo فئة. تمثّل مجموعة المعلومات بعد التحقق من صحة المخطط لعقدة XML تم التحقق منها في C++."
type: docs
weight: 3800
url: /ar/cpp/system.xml.schema/xmlschemainfo/
---
## XmlSchemaInfo class


يمثل مجموعة معلومات ما بعد التحقق من صحة المخطط لعقدة XML تم التحقق منها.

```cpp
class XmlSchemaInfo : public System::Xml::Schema::IXmlSchemaInfo
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_ContentType](./get_contenttype/)() | يرجع الكائن [XmlSchemaContentType](../xmlschemacontenttype/) الذي يتطابق مع نوع المحتوى لهذه العقدة XML التي تم التحقق منها. |
| [get_IsDefault](./get_isdefault/)() override | يرجع قيمة تشير إلى ما إذا تم تعيين هذه العقدة XML التي تم التحقق منها نتيجة لتطبيق قيمة افتراضية أثناء التحقق من صحة مخطط XML [Schema](../) Definition Language (XSD). |
| [get_IsNil](./get_isnil/)() override | يرجع قيمة تشير إلى ما إذا كانت قيمة هذه العقدة XML التي تم التحقق منها هي **nil**. |
| [get_MemberType](./get_membertype/)() override | يرجع نوع المخطط الديناميكي لهذه العقدة XML التي تم التحقق منها. |
| [get_SchemaAttribute](./get_schemaattribute/)() override | يرجع الكائن المجمّع [XmlSchemaAttribute](../xmlschemaattribute/) الذي يتطابق مع هذه العقدة XML التي تم التحقق منها. |
| [get_SchemaElement](./get_schemaelement/)() override | يرجع الكائن المجمّع [XmlSchemaElement](../xmlschemaelement/) الذي يتطابق مع هذه العقدة XML التي تم التحقق منها. |
| [get_SchemaType](./get_schematype/)() override | يرجع نوع مخطط XML الثابت [Schema](../) Definition Language (XSD) لهذه العقدة XML التي تم التحقق منها. |
| [get_Validity](./get_validity/)() override | يرجع قيمة [XmlSchemaValidity](../xmlschemavalidity/) لهذه العقدة XML التي تم التحقق منها. |
| [set_ContentType](./set_contenttype/)(XmlSchemaContentType) | يضبط كائن [XmlSchemaContentType](../xmlschemacontenttype/) الذي يتطابق مع نوع المحتوى لعقدة XML التي تم التحقق من صحتها. |
| [set_IsDefault](./set_isdefault/)(bool) | يضبط قيمة تشير إلى ما إذا تم تعيين عقدة XML التي تم التحقق من صحتها كنتيجة لتطبيق قيمة افتراضية أثناء التحقق من صحة مخطط XML [Schema](../) Definition Language (XSD). |
| [set_IsNil](./set_isnil/)(bool) | يضبط قيمة تشير إلى ما إذا كانت قيمة عقدة XML التي تم التحقق من صحتها هي **nil**. |
| [set_MemberType](./set_membertype/)(const SharedPtr\<XmlSchemaSimpleType\>\&) | يضبط نوع المخطط الديناميكي لعقدة XML التي تم التحقق من صحتها. |
| [set_SchemaAttribute](./set_schemaattribute/)(const SharedPtr\<XmlSchemaAttribute\>\&) | يضبط كائن [XmlSchemaAttribute](../xmlschemaattribute/) المُجمع الذي يتطابق مع عقدة XML التي تم التحقق من صحتها. |
| [set_SchemaElement](./set_schemaelement/)(const SharedPtr\<XmlSchemaElement\>\&) | يضبط كائن [XmlSchemaElement](../xmlschemaelement/) المُجمع الذي يتطابق مع عقدة XML التي تم التحقق من صحتها. |
| [set_SchemaType](./set_schematype/)(const SharedPtr\<XmlSchemaType\>\&) | يضبط نوع مخطط XML الثابت [Schema](../) Definition Language (XSD) لعقدة XML التي تم التحقق من صحتها. |
| [set_Validity](./set_validity/)(XmlSchemaValidity) | يضبط قيمة [XmlSchemaValidity](../xmlschemavalidity/) لعقدة XML التي تم التحقق من صحتها. |
| [XmlSchemaInfo](./xmlschemainfo/)() | يُنشئ مثيلاً جديدًا من الفئة [XmlSchemaInfo](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [IXmlSchemaInfo](../ixmlschemainfo/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
