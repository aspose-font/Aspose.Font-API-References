---
title: "الفئة System::Collections::Generic::KeyValuePair"
linktitle: "KeyValuePair"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Collections::Generic::KeyValuePair. زوج من المفتاح والقيمة. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً الفئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 3300
url: /ar/cpp/system.collections.generic/keyvaluepair/
---
## KeyValuePair class


زوج من المفتاح والقيمة. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً الفئة [System::SmartPtr](../../system/smartptr/) لإدارة كائنات هذا النوع.

```cpp
template<typename TKey,typename TValue>class KeyValuePair
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Key](./get_key/)() const | يحصل على المفتاح. |
| [get_Value](./get_value/)() const | يحصل على القيمة. |
| [GetHashCode](./gethashcode/)() const | يحسب تجزئة زوج المفتاح والقيمة عن طريق XOR لتجزئات المفتاح والقيمة. |
| [IsNull](./isnull/)() const | دائمًا يعيد false. |
| [KeyValuePair](./keyvaluepair/)() | مُهيئ زوج المفتاح والقيمة الفارغ. |
| [KeyValuePair](./keyvaluepair/)(const TKey\&, const TValue\&) | منشئ. |
| [KeyValuePair](./keyvaluepair/)(const std::pair\<OtherK, OtherV\>\&) | منشئ تحويل النوع. |
| [operator<](./operator_/)(const KeyValuePair\&) const | تصحيح للفئات الموروثة من [IComparer<KeyValuePair<TKey, TValue>>](../icomparer/)، لا تقوم بالمقارنة بأي شيء. |
| [ToString](./tostring/)() const | يحوّل زوج المفتاح والقيمة إلى سلسلة نصية. |

## انظر أيضًا

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
