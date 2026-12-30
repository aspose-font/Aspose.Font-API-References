---
title: "فئة System::Random"
linktitle: "Random"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Random. تمثل مولد أرقام عشوائية شبه عشوائي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء مثال من هذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت تشغيل و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 5800
url: /ar/cpp/system/random/
---
## Random class


تمثل مولد أرقام عشوائية شبه عشوائي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء مثال من هذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت تشغيل و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Random : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [IsNull](./isnull/)() const | دائمًا يعيد false. |
| virtual [Next](./next/)() | يعيد رقمًا عشوائيًا غير سالب أقل من القيمة القصوى int32. |
| virtual [Next](./next/)(int32_t) | يعيد رقمًا عشوائيًا غير سالب أقل من الحد الأقصى المحدد. |
| virtual [Next](./next/)(int32_t, int32_t) | يعيد رقمًا عشوائيًا ضمن النطاق المحدد. |
| virtual [NextBytes](./nextbytes/)(const ArrayPtr\<uint8_t\>\&) | يملأ عناصر مصفوفة البايتات المحددة بأرقام عشوائية. |
| virtual [NextDouble](./nextdouble/)() | يعيد رقمًا عشوائيًا بين 0.0 و 1.0. |
| [Random](./random/)() | يُهيئ مثالًا جديدًا باستخدام قيمة بذرة افتراضية تعتمد على الوقت. |
| [Random](./random/)(int32_t) | يُهيئ مثالًا جديدًا من فئة [System.Random](./)، باستخدام قيمة البذرة المحددة. |
## ملاحظات



```cpp
#include "system/random.h"
#include "system/smart_ptr.h"
#include <iostream>

int main()
{
  const auto rnd = System::MakeObject<System::Random>();

  // احصل على رقم شهر عشوائي واطبعه.
  auto monthNumber = rnd->Next(1, 13);
  std::cout << "Month: " << monthNumber << std::endl;

  // املأ المصفوفة بأرقام عشوائية.
  auto arr = System::MakeObject<System::Array<uint8_t>>(12);
  rnd->NextBytes(arr);

  // اطبع المصفوفة.
  for (auto i = 0; i < arr->get_Length(); ++i)
  {
    std::cout << static_cast<int>(arr[i]) << ' ';
  }
  std::cout << std::endl;

  return 0;
}
/*
This code example produces the following output:
Month: 4
177 213 89 240 68 182 18 96 109 131 1 78
*/
```

## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
