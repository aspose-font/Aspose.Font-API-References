---
title: "فئة System::Collections::Generic::IReadOnlyDictionary"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::Generic::IReadOnlyDictionary. واجهة لحاويات شبيهة بالقاموس للقراءة فقط. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2900
url: /ar/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


واجهة لحاويات شبيهة بالقاموس للقراءة فقط. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| معامل | الوصف |
| --- | --- |
| TKey | نوع المفتاح. |
| TValue | نوع القيمة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | معلومات RTTI. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | دالة جالب. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | يبحث عن القيمة ويسترجعها إذا وجدت. |

## انظر أيضًا

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
