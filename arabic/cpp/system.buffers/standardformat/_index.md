---
title: "System::Buffers::StandardFormat class"
linktitle: "StandardFormat"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::StandardFormat class. يمثل محدد تنسيق قياسي مع دقة اختيارية. يلتف حول رمز تنسيق (حرف واحد، مثل ''D'', ''X'', ''O'', أو ''\\\\0'' للتنسيق الافتراضي) ودقة اختيارية في النطاق [0, 99]. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 1000
url: /ar/cpp/system.buffers/standardformat/
---
## StandardFormat class


يمثل محدد تنسيق قياسي مع دقة اختيارية. يلتف حول رمز تنسيق (حرف واحد، مثل 'D'، 'X'، 'O'، أو '\\0' للتنسيق الافتراضي) ودقة اختيارية في النطاق [0, 99]. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../../system/smartptr/) لإدارة كائنات هذا النوع.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | يحدد ما إذا كان الكائن الحالي مساويًا للمعطى. |
| [get_Format](./get_format/)() const | يحصل على رمز التنسيق القياسي. |
| [get_IsDefault](./get_isdefault/)() const | يحدد ما إذا كانت هذه المثيلة تمثل التنسيق الافتراضي. |
| [get_Precision](./get_precision/)() const | يحصل على الدقة (عدد الأرقام) لهذا التنسيق، أو NoPrecision إذا لم توجد. |
| [GetHashCode](./gethashcode/)() const | يعيد رمز تجزئة للتنسيق الحالي [StandardFormat](./). |
| [StandardFormat](./standardformat/)() | ينشئ [StandardFormat](./) افتراضي يمثل التنسيق الافتراضي. |
| explicit [StandardFormat](./standardformat/)(char_t) | ينشئ [StandardFormat](./) بالرمز التنسيقي المحدد دون دقة. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | ينشئ [StandardFormat](./) بالرمز التنسيقي المحدد ومع دقة. |
| [ToString](./tostring/)() const | يعيد تمثيلًا نصيًا للتنسيق الحالي [StandardFormat](./). تُمثَّل مثيلات التنسيق الافتراضي كـ "default"؛ وإلا فإن التمثيل هو رمز التنسيق يليه اختياريًا الدقة، مثل "X"، "X4"، "O". |
## الحقول

| حقل | الوصف |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | الرمز المستخدم لتمثيل التنسيق الافتراضي. تُعتبر المثيلة التي يساوي Format فيها هذه القيمة (ويكون Precision فيها مساويًا لـ NoPrecision) افتراضية. |
| static constexpr [NoPrecision](./noprecision/) | القيمة القصوى للدقة التي يمكن تحديدها. الدقة التي تساوي هذه القيمة تعني "لا توجد دقة صريحة". |
## انظر أيضًا

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
