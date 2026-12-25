---
title: "فئة System::Xml::Schema::XmlAtomicValue"
linktitle: "XmlAtomicValue"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::Schema::XmlAtomicValue. تمثل القيمة المكتوبة لعنصر XML أو سمة تم التحقق منها. لا يمكن وراثة فئة XmlAtomicValue في C++."
type: docs
weight: 300
url: /ar/cpp/system.xml.schema/xmlatomicvalue/
---
## XmlAtomicValue class


تمثل القيمة المكتوبة لعنصر XML أو سمة تم التحقق منها. لا يمكن وراثة فئة [XmlAtomicValue](./).

```cpp
class XmlAtomicValue : public System::Xml::XPath::XPathItem
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Clone](./clone/)() | إرجاع نسخة من هذا الكائن [XmlAtomicValue](./). |
| [get_IsNode](./get_isnode/)() override | إرجاع قيمة تشير إلى ما إذا كان عنصر XML أو سمة تم التحقق منها هو عقدة [XPath](../../system.xml.xpath/) أم قيمة ذرية. |
| [get_TypedValue](./get_typedvalue/)() override | إرجاع عنصر XML أو سمة تم التحقق منها الحالي ككائن معبأ من النوع الأنسب وفقًا لنوع المخطط الخاص به. |
| [get_Value](./get_value/)() override | إرجاع قيمة [String](../../system/string/) لعنصر XML أو سمة تم التحقق منها. |
| [get_ValueAsBoolean](./get_valueasboolean/)() override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها كـ [Boolean](../../system/boolean/). |
| [get_ValueAsDateTime](./get_valueasdatetime/)() override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها كـ [DateTime](../../system/datetime/). |
| [get_ValueAsDouble](./get_valueasdouble/)() override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها كـ [Double](../../system/double/). |
| [get_ValueAsInt](./get_valueasint/)() override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها كـ [Int32](../../system/int32/). |
| [get_ValueAsLong](./get_valueaslong/)() override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها كـ [Int64](../../system/int64/). |
| [get_ValueType](./get_valuetype/)() override | إرجاع نوع عنصر XML أو سمة تم التحقق منها. |
| [get_XmlType](./get_xmltype/)() override | إرجاع الـ [XmlSchemaType](../xmlschematype/) لعنصر XML أو سمة تم التحقق منها. |
| [ToString](./tostring/)() const override | إرجاع قيمة [String](../../system/string/) لعنصر XML أو سمة تم التحقق منها. |
| [ValueAs](./valueas/)(const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>) override | إرجاع قيمة عنصر XML أو سمة تم التحقق منها بالنوع المحدد باستخدام كائن [IXmlNamespaceResolver](../../system.xml/ixmlnamespaceresolver/) المحدد لحل بادئات النطاق. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XPathItem](../../system.xml.xpath/xpathitem/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
