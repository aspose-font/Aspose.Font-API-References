---
title: "فئة System::Security::Cryptography::RSA"
linktitle: "RSA"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Security::Cryptography::RSA. الفئة الأساسية لتطبيقات خوارزمية RSA. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 3400
url: /ar/cpp/system.security.cryptography/rsa/
---
## RSA class


الفئة الأساسية لتطبيقات خوارزمية [RSA](./) . يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class RSA : public System::Security::Cryptography::AsymmetricAlgorithm
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [Create](./create/)() | إنشاء تنفيذ افتراضي لخوارزمية [RSA](./). |
| static [Create](./create/)(const String\&) | إنشاء تنفيذ افتراضي لخوارزمية [RSA](./). |
| static [Create](./create/)(int32_t) | إنشاء تنفيذ افتراضي لخوارزمية [RSA](./) مع حجم مفتاح محدد. |
| static [Create](./create/)(const RSAParameters\&) | إنشاء تنفيذ افتراضي لخوارزمية [RSA](./) مع معلمات محددة. |
| static [CreateFromXmlString](./createfromxmlstring/)(const String\&) | إنشاء تنفيذ افتراضي لخوارزمية [RSA](./) مع معلمات مشفرة بصيغة XML. |
| virtual [Decrypt](./decrypt/)(ByteArrayPtr, SharedPtr\<RSAEncryptionPadding\>) | فك تشفير البيانات المدخلة باستخدام وضع الحشو المحدد. |
| virtual [DecryptValue](./decryptvalue/)(ByteArrayPtr) | فك تشفير القيمة باستخدام المفتاح الخاص. |
| virtual [Encrypt](./encrypt/)(ByteArrayPtr, SharedPtr\<RSAEncryptionPadding\>) | تشفير البيانات المدخلة باستخدام وضع الحشو المحدد. |
| virtual [EncryptValue](./encryptvalue/)(ByteArrayPtr) | تشفير القيمة باستخدام المفتاح الخاص. |
| virtual [ExportParameters](./exportparameters/)(bool) | تصدير جميع المعلمات. |
| [FromXmlString](./fromxmlstring/)(String) override | تهيئة الكائن باستخدام معلمات مشفرة بصيغة XML. |
| [get_KeyExchangeAlgorithm](./get_keyexchangealgorithm/)() override | معلومات RTTI. |
| [get_SignatureAlgorithm](./get_signaturealgorithm/)() override | الحصول على خوارزمية التوقيع المرتبطة بكائن CSP. |
| virtual [ImportParameters](./importparameters/)(RSAParameters) | يستورد جميع المعلمات من بنية البيانات. |
| [SignData](./signdata/)(const ByteArrayPtr\&, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | حساب قيمة التجزئة للمصفوفة البيانات المحددة باستخدام خوارزمية التجزئة المحددة والحشو، وتوقيع النتيجة. |
| [SignData](./signdata/)(const ByteArrayPtr\&, int32_t, int32_t, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | حساب قيمة التجزئة للمصفوفة البيانات المحددة باستخدام خوارزمية التجزئة المحددة والحشو، وتوقيع النتيجة. |
| [SignData](./signdata/)(const StreamPtr\&, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | يحسب قيمة التجزئة لتدفق البيانات الثنائي المحدد باستخدام خوارزمية التجزئة المحددة والحشو، ويوقع النتيجة. |
| virtual [SignHash](./signhash/)(ByteArrayPtr, HashAlgorithmName, SharedPtr\<RSASignaturePadding\>) | يحسب التوقيع لقيمة التجزئة المحددة. |
| [ToXmlString](./toxmlstring/)(bool) override | يصدّر جميع المعلمات بتنسيق XML. |
| [VerifyData](./verifydata/)(const ByteArrayPtr\&, const ByteArrayPtr\&, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | يتحقق من أن توقيع البيانات المحددة صالح. |
| [VerifyData](./verifydata/)(const ByteArrayPtr\&, int32_t, int32_t, const ByteArrayPtr\&, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | يتحقق من أن توقيع البيانات المحددة صالح. |
| [VerifyData](./verifydata/)(const StreamPtr\&, const ByteArrayPtr\&, const HashAlgorithmName\&, const SharedPtr\<RSASignaturePadding\>\&) | يتحقق من أن توقيع تدفق الباينري المحدد صالح. |
| virtual [VerifyHash](./verifyhash/)(ByteArrayPtr, ByteArrayPtr, const HashAlgorithmName\&, SharedPtr\<RSASignaturePadding\>) | يتحقق من أن توقيع التجزئة المحددة صالح. |
## انظر أيضًا

* Class [AsymmetricAlgorithm](../asymmetricalgorithm/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
