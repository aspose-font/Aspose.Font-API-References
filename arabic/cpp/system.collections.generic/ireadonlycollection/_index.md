---
title: "فئة System::Collections::Generic::IReadOnlyCollection"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::IReadOnlyCollection فئة. واجهة مجموعة قراءة فقط للعناصر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 2800
url: /ar/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


واجهة مجموعة قراءة فقط للعناصر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_Count](./get_count/)() const | يحصل على عدد العناصر في المجموعة. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ThisType](./thistype/) | اسم نوع المجموعة. |
| [ValueType](./valuetype/) | معلومات RTTI. |

## انظر أيضًا

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
