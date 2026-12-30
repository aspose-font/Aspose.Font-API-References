---
title: "فئة System::Range"
linktitle: "النطاق"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Range. تمثّل نطاقًا بمعامل بداية ونهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 5900
url: /ar/cpp/system/range/
---
## Range class


يمثّل نطاقًا بمعامل بداية ونهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../smartptr/) لإدارة كائنات هذا النوع.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | ينشئ نطاقًا يبدأ من بداية المجموعة وينتهي عند الفهرس النهائي المحدد. |
| [Equals](./equals/)(const Range\&) const | يحدد ما إذا كان النطاق الحالي مساويًا للنطاق المحدد. |
| static [get_All](./get_all/)() | يرجع [Range](./) الذي يمثل المجموعة بأكملها. |
| [get_End](./get_end/)() const | يحصل على الفهرس End. |
| [get_Start](./get_start/)() const | يحصل على الفهرس Start. |
| [GetHashCode](./gethashcode/)() const | يرجع قيمة تجزئة للنطاق الحالي. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | يحسب الإزاحة الابتدائية ذات الصفر والطول للطول المحدد للمجموعة. |
| [Range](./range/)() | ينشئ نطاقًا فارغًا. |
| [Range](./range/)(const Index\&, const Index\&) | ينشئ [Range](./) من الفهارس البداية والنهاية المحددة. |
| static [StartAt](./startat/)(const Index\&) | ينشئ نطاقًا يبدأ من الفهرس البداية المحدد ويمتد إلى نهاية المجموعة. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
