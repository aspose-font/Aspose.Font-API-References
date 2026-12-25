---
title: "System::Xml::Schema::XmlSchemaObjectTable فئة"
linktitle: "XmlSchemaObjectTable"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaObjectTable فئة. توفر التجميعات للعناصر المحتواة في فئة XmlSchema (على سبيل المثال، Attributes، AttributeGroups، Elements، وما إلى ذلك) في C++."
type: docs
weight: 5300
url: /ar/cpp/system.xml.schema/xmlschemaobjecttable/
---
## XmlSchemaObjectTable class


يوفر التجميعات للعناصر المحتواة في فئة [XmlSchema](../xmlschema/) (على سبيل المثال، Attributes، AttributeGroups، Elements، وما إلى ذلك).

```cpp
class XmlSchemaObjectTable : public System::Collections::Generic::IEnumerable<System::Collections::Generic::KeyValuePair<SharedPtr<System::Xml::XmlQualifiedName>, SharedPtr<System::Xml::Schema::XmlSchemaObject>>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Contains](./contains/)(const SharedPtr\<XmlQualifiedName\>\&) | يحدد ما إذا كان الاسم المؤهل المحدد موجودًا في التجميع. |
| [get_Count](./get_count/)() | يعيد عدد العناصر المحتواة في [XmlSchemaObjectTable](./). |
| [get_Names](./get_names/)() | يعيد تجميعًا لجميع العناصر المسماة في [XmlSchemaObjectTable](./). |
| [get_Values](./get_values/)() | يعيد تجميعًا لجميع القيم لجميع العناصر في [XmlSchemaObjectTable](./). |
| [GetEnumerator](./getenumerator/)() override | يعيد عدادًا يمكنه التجول عبر [XmlSchemaObjectTable](./). |
| [idx_get](./idx_get/)(const SharedPtr\<XmlQualifiedName\>\&) | يعيد العنصر في [XmlSchemaObjectTable](./) المحدد بالاسم المؤهل. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
