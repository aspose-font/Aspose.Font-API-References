---
title: "System::Xml::Schema::XmlSchemaType الفئة"
linktitle: "XmlSchemaType"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaType الفئة. الفئة الأساسية لجميع الأنواع البسيطة والأنواع المركبة في C++."
type: docs
weight: 6800
url: /ar/cpp/system.xml.schema/xmlschematype/
---
## XmlSchemaType class


الفئة الأساسية لجميع الأنواع البسيطة والمعقدة.

```cpp
class XmlSchemaType : public System::Xml::Schema::XmlSchemaAnnotated
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_BaseSchemaType](./get_baseschematype/)() | يعيد نوع كائن ما بعد التجميع أو نوع بيانات XML المدمج [Schema](../) Definition Language (XSD)، عنصر simpleType، أو عنصر complexType. هذه قيمة مجموعة معلومات ما بعد تجميع المخطط. |
| [get_BaseXmlSchemaType](./get_basexmlschematype/)() | يعيد قيمة ما بعد التجميع للنوع الأساسي لهذا النوع من المخطط. |
| [get_Datatype](./get_datatype/)() | يعيد قيمة ما بعد التجميع لنوع البيانات للنوع المركب. |
| [get_DerivedBy](./get_derivedby/)() | يعيد معلومات ما بعد التجميع حول كيفية استنتاج هذا العنصر من نوعه الأساسي. |
| [get_Final](./get_final/)() | يعيد السمة النهائية لاستنتاج النوع التي تشير إلى ما إذا كان يُسمح بمزيد من الاستنتاجات. |
| [get_FinalResolved](./get_finalresolved/)() | يعيد تفسير ما بعد التجميع لقيمة [XmlSchemaType::get_Final](./get_final/). |
| virtual [get_IsMixed](./get_ismixed/)() | يعيد قيمة تشير إلى ما إذا كان لهذا النوع نموذج محتوى مختلط. هذه الدعوة صالحة فقط في نوع مركب. |
| [get_Name](./get_name/)() | يعيد اسم النوع. |
| [get_QualifiedName](./get_qualifiedname/)() | يعيد الاسم المؤهل للنوع المبني من الخاصية **Name** لهذا النوع. هذه قيمة بعد تجميع المخطط. |
| [get_TypeCode](./get_typecode/)() | يعيد [XmlTypeCode](../xmltypecode/) للنوع. |
| static [GetBuiltInComplexType](./getbuiltincomplextype/)(XmlTypeCode) | يعيد [XmlSchemaComplexType](../xmlschemacomplextype/) الذي يمثل النوع المركب المدمج للنوع المركب المحدد. |
| static [GetBuiltInComplexType](./getbuiltincomplextype/)(const SharedPtr\<XmlQualifiedName\>\&) | يعيد [XmlSchemaComplexType](../xmlschemacomplextype/) الذي يمثل النوع المركب المدمج للنوع المركب المحدد بالاسم المؤهل. |
| static [GetBuiltInSimpleType](./getbuiltinsimpletype/)(const SharedPtr\<XmlQualifiedName\>\&) | يعيد [XmlSchemaSimpleType](../xmlschemasimpletype/) الذي يمثل النوع البسيط المدمج للنوع البسيط المحدد بالاسم المؤهل. |
| static [GetBuiltInSimpleType](./getbuiltinsimpletype/)(XmlTypeCode) | يعيد [XmlSchemaSimpleType](../xmlschemasimpletype/) الذي يمثل النوع البسيط المدمج للنوع البسيط المحدد. |
| static [IsDerivedFrom](./isderivedfrom/)(SharedPtr\<XmlSchemaType\>, const SharedPtr\<XmlSchemaType\>\&, XmlSchemaDerivationMethod) | يعيد قيمة تشير إلى ما إذا كان نوع المخطط المشتق المحدد مشتقًا من نوع المخطط الأساسي المحدد. |
| [set_Final](./set_final/)(XmlSchemaDerivationMethod) | يضبط الخاصية النهائية لتشتق النوع التي تشير إلى ما إذا كان يُسمح بمزيد من الاشتقاقات. |
| virtual [set_IsMixed](./set_ismixed/)(bool) | يضبط قيمة تشير إلى ما إذا كان لهذا النوع نموذج محتوى مختلط. هذه الدعوة صالحة فقط في نوع مركب. |
| [set_Name](./set_name/)(const String\&) | يضبط اسم النوع. |
| [XmlSchemaType](./xmlschematype/)() | ينشئ نسخة جديدة من الفئة [XmlSchemaType](./). |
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
