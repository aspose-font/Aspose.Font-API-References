---
title: "System::Security::Cryptography::DSASignatureDeformatter فئة"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::DSASignatureDeformatter فئة. تُستخدم للتحقق من توقيعات DSA. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1100
url: /ar/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


تُستخدم للتحقق من توقيعات [DSA](../dsa/). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | منشئ. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | منشئ. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | يضبط خوارزمية التجزئة المستخدمة. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | يضبط المفتاح المستخدم للتحقق. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | يتحقق من توقيع [DSA](../dsa/) للهاش المحدد. |
## انظر أيضًا

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
