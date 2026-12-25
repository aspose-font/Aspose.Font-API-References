---
title: "System::Security::Cryptography::HMACSHA512 class"
linktitle: "HMACSHA512"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::HMACSHA512 class. رمز المصادقة المستند إلى التجزئة الذي يستخدم دالة التجزئة SHA512. تم تنفيذ جزئي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1900
url: /ar/cpp/system.security.cryptography/hmacsha512/
---
## HMACSHA512 class


رمز المصادقة المستند إلى التجزئة للرسائل [Authentication](../../system.security.authentication/) الذي يستخدم دالة التجزئة [SHA512](../sha512/). تم تنفيذ جزئي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class HMACSHA512 : public System::Security::Cryptography::HashAlgorithm
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [ComputeHash](./computehash/)(const ArrayPtr\<uint8_t\>\&) | يحسب [HMAC](../hmac/). |
| [HMACSHA512](./hmacsha512/)() | منشئ. |
| [HMACSHA512](./hmacsha512/)(const System::ArrayPtr\<uint8_t\>\&) | منشئ. |
## انظر أيضًا

* Class [HashAlgorithm](../hashalgorithm/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
