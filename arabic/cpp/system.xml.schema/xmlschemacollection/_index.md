---
title: "System::Xml::Schema::XmlSchemaCollection class"
linktitle: "XmlSchemaCollection"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaCollection class. يحتوي على ذاكرة تخزين مؤقتة لتعريفات مخطط XML (XSD) وXML-Data Reduced (XDR) في C++."
type: docs
weight: 1500
url: /ar/cpp/system.xml.schema/xmlschemacollection/
---
## XmlSchemaCollection class


يحتوي على ذاكرة تخزين مؤقتة لتعريفات XML [Schema](../) (XSD) وXML-Data Reduced (XDR).

```cpp
class XmlSchemaCollection : public System::Collections::Generic::IEnumerable<SharedPtr<System::Xml::Schema::XmlSchema>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const String\&, const String\&) | يضيف المخطط الموجود في عنوان URL المحدد إلى مجموعة المخططات. |
| [Add](./add/)(const String\&, const SharedPtr\<XmlReader\>\&) | يضيف المخطط الموجود في [XmlReader](../../system.xml/xmlreader/) إلى مجموعة المخططات. |
| [Add](./add/)(const String\&, const SharedPtr\<XmlReader\>\&, const SharedPtr\<System::Xml::XmlResolver\>\&) | يضيف المخطط الموجود في [XmlReader](../../system.xml/xmlreader/) إلى مجموعة المخططات. يتم استخدام [XmlResolver](../../system.xml/xmlresolver/) المحدد لحل أي موارد خارجية. |
| [Add](./add/)(const SharedPtr\<XmlSchema\>\&) | يضيف الـ [XmlSchema](../xmlschema/) إلى المجموعة. |
| [Add](./add/)(const SharedPtr\<XmlSchema\>\&, const SharedPtr\<System::Xml::XmlResolver\>\&) | يضيف الـ [XmlSchema](../xmlschema/) إلى المجموعة. يتم استخدام [XmlResolver](../../system.xml/xmlresolver/) المحدد لحل أي مراجع خارجية. |
| [Add](./add/)(const SharedPtr\<XmlSchemaCollection\>\&) | يضيف جميع المساحات الاسمية المعرفة في المجموعة المعطاة (بما في ذلك المخططات المرتبطة بها) إلى هذه المجموعة. |
| [Contains](./contains/)(const SharedPtr\<XmlSchema\>\&) | يعيد قيمة تشير إلى ما إذا كان **targetNamespace** الخاص بـ [XmlSchema](../xmlschema/) المحدد موجودًا في المجموعة. |
| [Contains](./contains/)(const String\&) | يعيد قيمة تشير إلى ما إذا كان هناك مخطط بالمساحة الاسمية المحددة موجودًا في المجموعة. |
| [CopyTo](./copyto/)(const ArrayPtr\<SharedPtr\<XmlSchema\>\>\&, int32_t) | ينسخ جميع كائنات [XmlSchema](../xmlschema/) من هذه المجموعة إلى المصفوفة المعطاة بدءًا من الفهرس المحدد. |
| [get_Count](./get_count/)() | يعيد عدد المساحات الاسمية المعرفة في هذه المجموعة. |
| [get_NameTable](./get_nametable/)() | يعيد جدول الأسماء [XmlNameTable](../../system.xml/xmlnametable/) الافتراضي المستخدم بواسطة [XmlSchemaCollection](./) عند تحميل مخططات جديدة. |
| [GetEnumerator](./getenumerator/)() override | يوفر دعمًا للتكرار عبر مجموعة المخططات. |
| [idx_get](./idx_get/)(const String\&) | يعيد الـ [XmlSchema](../xmlschema/) المرتبط بعنوان URI للمساحة الاسمية المعطاة. |
| [XmlSchemaCollection](./xmlschemacollection/)() | ينشئ مثيلًا جديدًا من الفئة [XmlSchemaCollection](./). |
| [XmlSchemaCollection](./xmlschemacollection/)(const SharedPtr\<XmlNameTable\>\&) | ينشئ مثيلًا جديدًا من الفئة [XmlSchemaCollection](./) مع الـ [XmlNameTable](../../system.xml/xmlnametable/) المحدد. يتم استخدام الـ [XmlNameTable](../../system.xml/xmlnametable/) عند تحميل المخططات. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [ValidationEventHandler](./validationeventhandler/) | يضبط معالج حدث لتلقي معلومات حول أخطاء التحقق من صحة XDR ومخطط XML. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات


## Deprecated
فئة XmlSchemaCollection قديمة. استخدم XmlSchemaSet بدلاً من ذلك.

يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
