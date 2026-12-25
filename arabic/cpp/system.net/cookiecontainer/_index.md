---
title: "System::Net::CookieContainer فئة"
linktitle: "CookieContainer"
second_title: "Aspose.Font لـ C++"
description: "System::Net::CookieContainer فئة. يوفر حاوية لكائنات CookieCollection-class. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 500
url: /ar/cpp/system.net/cookiecontainer/
---
## CookieContainer class


يوفر حاوية لكائنات CookieCollection-class. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class CookieContainer : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(System::SharedPtr\<Cookie\>) | يضيف ملف تعريف الارتباط إلى المجموعة. |
| [Add](./add/)(System::SharedPtr\<Cookie\>, bool) | يضيف ملف تعريف الارتباط إلى المجموعة. |
| [Add](./add/)(System::SharedPtr\<CookieCollection\>) | ينسخ ملفات تعريف الارتباط من المجموعة المحددة إلى الحالية. |
| [Add](./add/)(System::SharedPtr\<Uri\>, System::SharedPtr\<Cookie\>) | يضيف ملف تعريف الارتباط للعنوان (URI) المحدد. |
| [Add](./add/)(System::SharedPtr\<Uri\>, System::SharedPtr\<CookieCollection\>) | ينسخ ملفات تعريف الارتباط من المجموعة المحددة للعنوان (URI) المحدد إلى المجموعة الحالية. |
| [CookieContainer](./cookiecontainer/)() | ينشئ نسخة جديدة. |
| [CookieContainer](./cookiecontainer/)(int32_t) | ينشئ نسخة جديدة. |
| [CookieContainer](./cookiecontainer/)(int32_t, int32_t, int32_t) | ينشئ نسخة جديدة. |
| [CookieCutter](./cookiecutter/)(System::SharedPtr\<Uri\>, String, String, bool) | ينسخ ملفات تعريف الارتباط من رأس HTTP المحدد للعنوان (URI) المحدد إلى المجموعة الحالية. |
| [get_Capacity](./get_capacity/)() | يحصل على سعة المجموعة. |
| [get_Count](./get_count/)() | يعيد عدد عناصر المجموعة. |
| [get_MaxCookieSize](./get_maxcookiesize/)() | يحصل على الحد الأقصى لحجم ملف تعريف الارتباط. |
| [get_PerDomainCapacity](./get_perdomaincapacity/)() | يحصل على سعة المجموعة لكل نطاق. |
| [GetCookieHeader](./getcookieheader/)(System::SharedPtr\<Uri\>) | إرجاع رأس HTTP يحتوي على ملفات تعريف الارتباط المرتبطة بعنوان URI المحدد. |
| [GetCookieHeader](./getcookieheader/)(System::SharedPtr\<Uri\>, String\&) | إرجاع رأس HTTP يحتوي على ملفات تعريف الارتباط المرتبطة بعنوان URI المحدد. |
| [GetCookies](./getcookies/)(System::SharedPtr\<Uri\>) | إرجاع مجموعة من ملفات تعريف الارتباط المرتبطة بعنوان URI المحدد. |
| [InternalGetCookies](./internalgetcookies/)(System::SharedPtr\<Uri\>) | إرجاع مجموعة من ملفات تعريف الارتباط المرتبطة بعنوان URI المحدد. |
| [IsLocalDomain](./islocaldomain/)(String) | يتحقق مما إذا كان النطاق المحدد هو localhost. |
| [set_Capacity](./set_capacity/)(int32_t) | يضبط سعة المجموعة. |
| [set_MaxCookieSize](./set_maxcookiesize/)(int32_t) | يضبط الحد الأقصى لحجم ملف تعريف الارتباط. |
| [set_PerDomainCapacity](./set_perdomaincapacity/)(int32_t) | يضبط سعة المجموعة لكل نطاق. |
| [SetCookies](./setcookies/)(System::SharedPtr\<Uri\>, String) | ينسخ ملفات تعريف الارتباط من الرأس المحدد إلى المجموعة ويربطها بعنوان URI المحدد. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [DefaultCookieLengthLimit](./defaultcookielengthlimit/) | الحد الأقصى لحجم ملف تعريف الارتباط. |
| static [DefaultCookieLimit](./defaultcookielimit/) | معلومات RTTI. |
| static [DefaultPerDomainCookieLimit](./defaultperdomaincookielimit/) | الحد الأقصى لعدد عناصر المجموعة لكل نطاق. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
