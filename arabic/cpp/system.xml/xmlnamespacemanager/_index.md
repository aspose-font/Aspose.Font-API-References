---
title: "فئة System::Xml::XmlNamespaceManager"
linktitle: "XmlNamespaceManager"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::XmlNamespaceManager. تقوم بحل وإضافة وإزالة المساحات الاسمية إلى مجموعة وتوفر إدارة النطاق لهذه المساحات الاسمية في C++."
type: docs
weight: 2300
url: /ar/cpp/system.xml/xmlnamespacemanager/
---
## XmlNamespaceManager class


يقوم بحل وإضافة وإزالة مساحات الأسماء إلى مجموعة ويوفر إدارة النطاق لهذه المساحات.

```cpp
class XmlNamespaceManager : public System::Xml::IXmlNamespaceResolver,
                            public System::Collections::Generic::IEnumerable<String>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [AddNamespace](./addnamespace/)(String, String) | يضيف مساحة الاسم المحددة إلى المجموعة. |
| virtual [get_DefaultNamespace](./get_defaultnamespace/)() | يعيد عنوان URI لمساحة الاسم الافتراضية. |
| virtual [get_NameTable](./get_nametable/)() | يعيد الـ [XmlNameTable](../xmlnametable/) المرتبط بهذا الكائن. |
| [GetEnumerator](./getenumerator/)() override | يعيد عدّادًا لاستخدامه في التكرار عبر المساحات الاسمية في الـ [XmlNamespaceManager](./). |
| [GetNamespacesInScope](./getnamespacesinscope/)(XmlNamespaceScope) override | يعيد مجموعة من أسماء المساحات الاسمية مفهرسة بالبادئة يمكن استخدامها لتعداد المساحات الاسمية الحالية في النطاق. |
| virtual [HasNamespace](./hasnamespace/)(String) | يعيد قيمة تشير إلى ما إذا كان البادئة المقدمة لديها مساحة اسم معرفة للنطاق الحالي المدفوع. |
| [LookupNamespace](./lookupnamespace/)(const String\&) override | يعيد عنوان URI لمساحة الاسم للبادئة المحددة. |
| [LookupPrefix](./lookupprefix/)(const String\&) override | يبحث عن البادئة المعلنة لمساحة الاسم ذات عنوان URI المحدد. |
| virtual [PopScope](./popscope/)() | يزيل نطاق مساحة اسم من المكدس. |
| virtual [PushScope](./pushscope/)() | يدفع نطاق مساحة اسم إلى المكدس. |
| virtual [RemoveNamespace](./removenamespace/)(String, String) | يزيل مساحة الاسم المحددة للبادئة المحددة. |
| [XmlNamespaceManager](./xmlnamespacemanager/)(const SharedPtr\<XmlNameTable\>\&) | ينشئ مثيلاً جديداً للفئة [XmlNamespaceManager](./) باستخدام الـ [XmlNameTable](../xmlnametable/) المحدد. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [IXmlNamespaceResolver](../ixmlnamespaceresolver/)
* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
