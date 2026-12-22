---
title: "الفئة System::Xml::Xsl::XsltArgumentList"
linktitle: "XsltArgumentList"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Xml::Xsl::XsltArgumentList. تحتوي على عدد متغيّر من الوسائط التي تكون إما معلمات XSLT أو كائنات امتداد في C++."
type: docs
weight: 400
url: /ar/cpp/system.xml.xsl/xsltargumentlist/
---
## XsltArgumentList class


يحتوي على عدد متغيّر من الوسائط التي إما تكون معلمات XSLT أو كائنات امتداد.

```cpp
class XsltArgumentList : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddExtensionObject](./addextensionobject/)(const String\&, const SharedPtr\<Object\>\&) | يضيف كائنًا جديدًا إلى [XsltArgumentList](./) ويربطه بمعرف مساحة الاسم URI. |
| [AddParam](./addparam/)(const String\&, const String\&, const SharedPtr\<Object\>\&) | يضيف معلمة إلى [XsltArgumentList](./) ويربطها بالاسم المؤهل لمساحة الاسم. |
| [Clear](./clear/)() | يزيل جميع المعلمات والكائنات الإضافية من [XsltArgumentList](./). |
| [GetExtensionObject](./getextensionobject/)(const String\&) | يعيد الكائن المرتبط بمساحة الاسم المعطاة. |
| [GetParam](./getparam/)(const String\&, const String\&) | يعيد المعلمة المرتبطة بالاسم المؤهل لمساحة الاسم. |
| [RemoveExtensionObject](./removeextensionobject/)(const String\&) | يزيل الكائن الذي يحمل معرف مساحة الاسم URI من [XsltArgumentList](./). |
| [RemoveParam](./removeparam/)(const String\&, const String\&) | يزيل المعلمة من [XsltArgumentList](./). |
| [XsltArgumentList](./xsltargumentlist/)() | ينفذ نسخة جديدة من [XsltArgumentList](./). |
## الحقول

| حقل | الوصف |
| --- | --- |
| [XsltMessageEncountered](./xsltmessageencountered/) | يحدث عندما يتم تحديد رسالة في ورقة الأنماط بواسطة العنصر **xsl:message**. |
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
