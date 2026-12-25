---
title: "System::Xml::Schema::XmlSchemaComplexType فئة"
linktitle: "XmlSchemaComplexType"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Schema::XmlSchemaComplexType فئة. تمثل العنصر complexType من XML Schema كما هو محدد من قبل اتحاد الويب العالمي (W3C). هذه الفئة تعرف نوعًا مركبًا يحدد مجموعة السمات ومحتوى عنصر في C++."
type: docs
weight: 2100
url: /ar/cpp/system.xml.schema/xmlschemacomplextype/
---
## XmlSchemaComplexType class


يمثل العنصر **complexType** من XML [Schema](../) كما هو محدد من قبل اتحاد [Web](../../system.web/) العالمي (W3C). هذه الفئة تعرف نوعًا مركبًا يحدد مجموعة السمات ومحتوى عنصر.

```cpp
class XmlSchemaComplexType : public System::Xml::Schema::XmlSchemaType
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_AnyAttribute](./get_anyattribute/)() | يرجع القيمة للمكوّن [XmlSchemaAnyAttribute](../xmlschemaanyattribute/) من النوع المركب. |
| [get_Attributes](./get_attributes/)() | يرجع مجموعة السمات للنوع المركب. |
| [get_AttributeUses](./get_attributeuses/)() | يرجع مجموعة جميع السمات المتوافقة لهذا النوع المركب وأنواعه الأساسية. |
| [get_AttributeWildcard](./get_attributewildcard/)() | يرجع القيمة بعد التجميع لـ **anyAttribute** لهذا النوع المركب وأنواعه الأساسية. |
| [get_Block](./get_block/)() | يرجع السمة **block**. |
| [get_BlockResolved](./get_blockresolved/)() | يرجع القيمة بعد أن يتم تجميع النوع إلى مجموعة معلومات ما بعد التحقق من المخطط (infoset). هذه القيمة تشير إلى كيفية تطبيق النوع عندما يُستخدم **xsi:type** في مستند الحالة. |
| [get_ContentModel](./get_contentmodel/)() | يرجع [XmlSchemaContentModel](../xmlschemacontentmodel/) بعد التجميع لهذا النوع المركب. |
| [get_ContentType](./get_contenttype/)() | يرجع نموذج المحتوى للنوع المركب الذي يحتفظ بالقيمة بعد التجميع. |
| [get_ContentTypeParticle](./get_contenttypeparticle/)() | يرجع الجسيم الذي يحتفظ بالقيمة بعد التجميع لـ [XmlSchemaComplexType::get_ContentType](./get_contenttype/) الجسيم. |
| [get_IsAbstract](./get_isabstract/)() | يرجع المعلومات التي تحدد ما إذا كان العنصر **complexType** يمكن استخدامه في مستند الحالة. |
| [get_IsMixed](./get_ismixed/)() override | يرجع المعلومات التي تحدد ما إذا كان النوع المركب يحتوي على نموذج محتوى مختلط (علامات داخل المحتوى). |
| [get_Particle](./get_particle/)() | يرجع نوع المُركّب كواحد من الفئات [XmlSchemaGroupRef](../xmlschemagroupref/)، [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaAll](../xmlschemaall/)، أو [XmlSchemaSequence](../xmlschemasequence/). |
| [set_AnyAttribute](./set_anyattribute/)(const SharedPtr\<XmlSchemaAnyAttribute\>\&) | يضبط القيمة للمكوّن [XmlSchemaAnyAttribute](../xmlschemaanyattribute/) للنوع المركب. |
| [set_Block](./set_block/)(XmlSchemaDerivationMethod) | يضبط السمة **block**. |
| [set_ContentModel](./set_contentmodel/)(const SharedPtr\<XmlSchemaContentModel\>\&) | يضبط [XmlSchemaContentModel](../xmlschemacontentmodel/) بعد التجميع لهذا النوع المركب. |
| [set_IsAbstract](./set_isabstract/)(bool) | يضبط المعلومات التي تحدد ما إذا كان العنصر **complexType** يمكن استخدامه في مستند الحالة. |
| [set_IsMixed](./set_ismixed/)(bool) override | يضبط المعلومات التي تحدد ما إذا كان النوع المركب يحتوي على نموذج محتوى مختلط (علامات داخل المحتوى). |
| [set_Particle](./set_particle/)(const SharedPtr\<XmlSchemaParticle\>\&) | يضبط نوع المُركّب كواحد من الفئات [XmlSchemaGroupRef](../xmlschemagroupref/)، [XmlSchemaChoice](../xmlschemachoice/)، [XmlSchemaAll](../xmlschemaall/)، أو [XmlSchemaSequence](../xmlschemasequence/). |
| [XmlSchemaComplexType](./xmlschemacomplextype/)() | ينشئ مثيلًا جديدًا للفئة [XmlSchemaComplexType](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlSchemaType](../xmlschematype/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
