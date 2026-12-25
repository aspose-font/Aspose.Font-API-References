---
title: "System::Collections::Generic::HashSet فئة"
linktitle: "HashSet"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::HashSet فئة. إعلان مسبق لفئة HashSet في C++."
type: docs
weight: 1800
url: /ar/cpp/system.collections.generic/hashset/
---
## HashSet class


إعلان مسبق لفئة [HashSet](./).

```cpp
template<typename T>class HashSet : public System::Collections::Generic::BaseSet<T, std::unordered_set<T, EqualityComparerHashAdapter<T>, EqualityComparerAdapter<T>, System::Details::CollectionHelpers::ContainerPointerMode<T>::allocator_type>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [HashSet](./hashset/)() | معلومات RTTI. |
| [HashSet](./hashset/)(int) | ينشئ مجموعة فارغة بسعة محددة. |
| [HashSet](./hashset/)(const SharedPtr\<IEqualityComparer\<T\>\>\&) | ينشئ مجموعة فارغة تستخدم المقارن المتساوي المحدد. |
| [HashSet](./hashset/)(const SharedPtr\<IEnumerable\<T\>\>\&) | ينشئ HashSet بناءً على قيم قابلة للتعداد. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [BaseType](./basetype/) | النوع الأساسي. |
| [ThisPtr](./thisptr/) | نوع المؤشر. |
| [ThisType](./thistype/) | النوع الذاتي. |
## ملاحظات


تنفيذ مجموعة يعتمد على التجزئة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [BaseSet](../baseset/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
