---
title: "System::Security::Cryptography::DSASignatureFormatter فئة"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::DSASignatureFormatter فئة. تُستخدم لإنشاء توقيع DSA. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1200
url: /ar/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


تُستخدم لإنشاء توقيع [DSA](../dsa/). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | ينشئ توقيع [DSA](../dsa/) للمختصر المحدد. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | منشئ. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | منشئ. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | يضبط خوارزمية التجزئة المستخدمة. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | يضبط المفتاح المستخدم للتوقيع. |
## انظر أيضًا

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
