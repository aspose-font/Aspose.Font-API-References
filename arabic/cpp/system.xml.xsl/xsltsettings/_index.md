---
title: "System::Xml::Xsl::XsltSettings class"
linktitle: "XsltSettings"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Xsl::XsltSettings class. يحدد ميزات XSLT التي يجب دعمها أثناء تنفيذ ورقة أنماط XSLT في C++."
type: docs
weight: 800
url: /ar/cpp/system.xml.xsl/xsltsettings/
---
## XsltSettings class


يحدد ميزات XSLT التي يجب دعمها أثناء تنفيذ ورقة نمط XSLT.

```cpp
class XsltSettings : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [get_Default](./get_default/)() | يعيد كائنًا من نوع [XsltSettings](./) بإعدادات افتراضية. تم تعطيل دعم دالة XSLT **document()** وكتل السكريبت المدمجة. |
| [get_EnableDocumentFunction](./get_enabledocumentfunction/)() | يعيد قيمة تشير إلى ما إذا كان يجب تمكين دعم دالة XSLT **document()**. |
| [get_EnableScript](./get_enablescript/)() | يعيد قيمة تشير إلى ما إذا كان يجب تمكين دعم كتل السكريبت المدمجة. |
| static [get_TrustedXslt](./get_trustedxslt/)() | يعيد كائنًا من نوع [XsltSettings](./) يتيح دعم دالة XSLT **document()** وكتل السكريبت المدمجة. |
| [set_EnableDocumentFunction](./set_enabledocumentfunction/)(bool) | يضبط قيمة تشير إلى ما إذا كان يجب تمكين دعم دالة XSLT **document()**. |
| [set_EnableScript](./set_enablescript/)(bool) | يضبط قيمة تشير إلى ما إذا كان يجب تمكين دعم كتل السكريبت المدمجة. |
| [XsltSettings](./xsltsettings/)() | ينشئ نسخة جديدة من فئة [XsltSettings](./) بإعدادات افتراضية. |
| [XsltSettings](./xsltsettings/)(bool, bool) | ينشئ نسخة جديدة من فئة [XsltSettings](./) بالإعدادات المحددة. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Xml::Xsl](../)
* Library [Aspose.Font for C++](../../)
