---
title: "فئة System::Collections::Generic::SimpleEnumerator"
linktitle: "SimpleEnumerator"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::Generic::SimpleEnumerator. فئة مكرّر لحاويات بسيطة تحتفظ بالعناصر مباشرةً باستخدام دالتي rbegin() و rend(). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احْتَفِظ دائمًا بهذه الفئة داخل مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 4400
url: /ar/cpp/system.collections.generic/simpleenumerator/
---
## SimpleEnumerator class


فئة مكرّر للحاويات البسيطة التي تحتفظ بالعناصر مباشرةً باستخدام دالتي rbegin() و rend(). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احْتَفِظ دائمًا بهذه الفئة داخل المؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename Container,typename Element>class SimpleEnumerator : public System::Collections::Generic::BaseEnumerator<Container, typename Container::value_type>
```


| معامل | الوصف |
| --- | --- |
| حاوية | نوع الحاوية للتجول عبرها. |
| Element | نوع العنصر. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [CloneIterator](./cloneiterator/)() const override | ينسخ المُكرِّر الحالي. |
| [get_Current](./get_current/)() const override | يحصل على العنصر 'الحالي'. |
| [SimpleEnumerator](./simpleenumerator/)(Object::ptr, Container\&) | ينشئ مكرّرًا بسيطًا. |

## انظر أيضًا

* Class [BaseEnumerator](../baseenumerator/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
