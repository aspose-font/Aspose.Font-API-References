---
title: "الفئة System::Security::Cryptography::RandomNumberGenerator"
linktitle: "RandomNumberGenerator"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::RandomNumberGenerator class. فئة مجردة للمولدات العشوائية لتوريثها. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2600
url: /ar/cpp/system.security.cryptography/randomnumbergenerator/
---
## RandomNumberGenerator class


فئة مجردة للمولدات العشوائية لتوريثها. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class RandomNumberGenerator : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [Create](./create/)() | ينشئ مثيلًا للتنفيذ الافتراضي لمولد أرقام عشوائية تشفيرية يمكن استخدامه لتوليد بيانات عشوائية. غير مُطبق. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<uint8_t\>) | يملأ عناصر المصفوفة الموجودة بالبايتات العشوائية. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<uint8_t\>, int, int) | يملأ شريحة المصفوفة الموجودة بالبايتات العشوائية. |
| virtual [GetBytes](./getbytes/)(System::Details::ArrayView\<uint8_t\>) | يملأ عناصر عرض المصفوفة الموجودة بالبايتات العشوائية. |
| virtual [GetBytes](./getbytes/)(System::Details::ArrayView\<uint8_t\>, int, int) | يملأ شريحة عرض المصفوفة الموجودة بالبايتات العشوائية. |
| [GetBytes](./getbytes/)(System::Details::StackArray\<uint8_t, N\>\&) | يملأ عناصر مصفوفة المكدس الموجودة بالبايتات العشوائية. |
| [GetBytes](./getbytes/)(System::Details::StackArray\<uint8_t, N\>\&, int, int) | يملأ شريحة مصفوفة المكدس الموجودة بالبايتات العشوائية. |
| virtual [GetNonZeroBytes](./getnonzerobytes/)(ArrayPtr\<uint8_t\>) | يملأ عناصر المصفوفة الموجودة بالبايتات العشوائية غير الصفرية. |
| virtual [GetNonZeroBytes](./getnonzerobytes/)(System::Details::ArrayView\<uint8_t\>) | يملأ عناصر عرض المصفوفة الموجودة بالبايتات العشوائية غير الصفرية. |
| [GetNonZeroBytes](./getnonzerobytes/)(System::Details::StackArray\<uint8_t, N\>\&) | يملأ عناصر مصفوفة المكدس الموجودة بالبايتات العشوائية غير الصفرية. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
