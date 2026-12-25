---
title: "فئة System::Reflection::ParameterInfo"
linktitle: "ParameterInfo"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Reflection::ParameterInfo. تكتشف سمات المعامل وتوفر الوصول إلى بيانات التعريف الخاصة به. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت تشغيل أو أعطال تأكيد. احرص دائماً على لف هذه الفئة داخل مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1000
url: /ar/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


تكتشف سمات المعامل وتوفر الوصول إلى بيانات التعريف الخاصة به. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت تشغيل أو أعطال تأكيد. احرص دائماً على لف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class ParameterInfo : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | يحصل على القيمة الافتراضية للمعامل. |
| [get_IsIn](./get_isin/)() const | يحصل على قيمة تشير إلى ما إذا كان هذا معامل إدخال. |
| [get_IsOptional](./get_isoptional/)() const | يحصل على قيمة تشير إلى ما إذا كان هذا المعامل اختياريًا. |
| [get_IsOut](./get_isout/)() const | يحصل على قيمة تشير إلى ما إذا كان هذا معامل إخراج. |
| [get_IsRetval](./get_isretval/)() const | يحصل على قيمة تشير إلى ما إذا كان هذا معامل Retval. |
| [get_Name](./get_name/)() const | يحصل على اسم المعامل. |
| [get_ParameterType](./get_parametertype/)() const | يحصل على نوع هذا المعامل. |
| [get_Position](./get_position/)() const | يحصل على الموضع الصفري للمعامل في قائمة المعاملات الرسمية. |
| [ParameterInfo](./parameterinfo/)() | يُهيئ نسخة جديدة من الفئة [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | يُهيئ نسخة جديدة من الفئة [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | يضبط اسم المعامل. |
| [SetOptional](./setoptional/)(bool) | يضبط علامة الاختياري. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | يضبط نوع المعامل. |
| [SetPosition](./setposition/)(int) | يضبط موضع المعامل في قائمة المعاملات. |
| [ToString](./tostring/)() const override | يرجع سلسلة تمثل الـ [ParameterInfo](./) الحالي. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
