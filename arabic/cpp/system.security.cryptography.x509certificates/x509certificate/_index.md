---
title: "System::Security::Cryptography::X509Certificates::X509Certificate class"
linktitle: "X509Certificate"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::X509Certificates::X509Certificate class. شهادة X.509 الإصدار 3. لا تُدعم الشهادات المشفرة. يُدعم فقط علم X509KeyStorageFlags::DefaultKeySet. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 600
url: /ar/cpp/system.security.cryptography.x509certificates/x509certificate/
---
## X509Certificate class


شهادة X.509 الإصدار 3. لا تُدعم الشهادات المشفرة. يُدعم فقط العلم [X509KeyStorageFlags::DefaultKeySet](../x509keystorageflags/). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
class X509Certificate : public virtual System::Object,
                        public System::IDisposable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [CreateFromCertFile](./createfromcertfile/)(const String\&) | ينشئ شهادة من ملف PKCS7 المحدد. |
| static [CreateFromSignedFile](./createfromsignedfile/)(const String\&) | ينشئ شهادة من الملف الموقع المحدد. |
| [Dispose](./dispose/)() override | لا يفعل شيئًا. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | يقارن شهادتين. |
| virtual [Export](./export/)(X509ContentType) const | يصدّر الكائن الحالي إلى مصفوفة بايت باستخدام الصيغة المحددة. غير مُنفَّذ. |
| virtual [Export](./export/)(X509ContentType, const SecureStringPtr\&) const | يصدّر الكائن الحالي إلى مصفوفة بايت باستخدام الصيغة المحددة. غير مُنفَّذ. |
| virtual [Export](./export/)(X509ContentType, const String\&) const | يصدّر الكائن الحالي إلى مصفوفة بايت باستخدام الصيغة المحددة. غير مُنفَّذ. |
| [get_Handle](./get_handle/)() const | يسترجع مقبضًا لسياق شهادة Microsoft Cryptographic API. |
| [get_Issuer](./get_issuer/)() const | يسترجع اسم سلطة الشهادة التي أصدرّت شهادة X.509v3. |
| [get_Subject](./get_subject/)() const | يسترجع الاسم المميز للموضوع من الشهادة. |
| virtual [GetCertHash](./getcerthash/)() const | يسترجع التجزئة للكائن الحالي كمصفوفة من البايتات. |
| virtual [GetCertHash](./getcerthash/)(const HashAlgorithmName\&) const | يسترجع التجزئة للكائن الحالي كمصفوفة من البايتات. |
| virtual [GetCertHashString](./getcerthashstring/)() const | يسترجع تجزئة [SHA1](../../system.security.cryptography/sha1/) للكائن الحالي كسلسلة ست عشرية. |
| virtual [GetCertHashString](./getcerthashstring/)(const HashAlgorithmName\&) const | يسترجع تجزئة [SHA1](../../system.security.cryptography/sha1/) للكائن الحالي كسلسلة ست عشرية. |
| virtual [GetEffectiveDateString](./geteffectivedatestring/)() const | يسترجع تاريخ السريان لـ sertificate الحالي. |
| virtual [GetExpirationDateString](./getexpirationdatestring/)() const | يسترجع تاريخ الانتهاء لـ sertificate الحالي. |
| virtual [GetFormat](./getformat/)() const | يسترجع اسم تنسيق الشهادة. |
| [GetHashCode](./gethashcode/)() const override | يسترجع رمز تجزئة الشهادة. |
| virtual [GetIssuerName](./getissuername/)() const | يسترجع اسم سلطة التصديق التي أصدرّت الشهادة الحالية. |
| virtual [GetKeyAlgorithm](./getkeyalgorithm/)() const | يسترجع معلومات المفتاح للشهادة الحالية كسلسلة. |
| virtual [GetKeyAlgorithmParameters](./getkeyalgorithmparameters/)() const | يسترجع معلومات المفتاح للشهادة الحالية كمصفوفة من البايتات. |
| virtual [GetKeyAlgorithmParametersString](./getkeyalgorithmparametersstring/)() const | يسترجع معلومات المفتاح للشهادة الحالية كسلسلة ست عشرية. |
| virtual [GetName](./getname/)() const | يسترجع اسم الكيان الذي أُصدرت له sertificate الحالية. |
| virtual [GetPublicKey](./getpublickey/)() const | يسترجع المفتاح العام من الشهادة كمصفوفة من البايتات. |
| virtual [GetPublicKeyString](./getpublickeystring/)() const | يسترجع المفتاح العام من الشهادة كسلسلة ست عشرية. |
| virtual [GetRawCertData](./getrawcertdata/)() const | يسترجع البيانات الخام من الشهادة كمصفوفة من البايتات. |
| virtual [GetRawCertDataString](./getrawcertdatastring/)() const | يسترجع البيانات الخام من الشهادة كسلسلة ست عشرية. |
| virtual [GetSerialNumber](./getserialnumber/)() const | يسترجع الرقم التسلسلي من الشهادة كمصفوفة من البايتات. |
| virtual [GetSerialNumberString](./getserialnumberstring/)() const | يسترجع الرقم التسلسلي من الشهادة كسلسلة ست عشرية. |
| virtual [Import](./import/)(const String\&, const SecureStringPtr\&, X509KeyStorageFlags) | يستورد المعلومات من ملف الشهادة المحدد. غير مُنفَّذ. |
| virtual [Import](./import/)(const String\&, const String\&, X509KeyStorageFlags) | يستورد المعلومات من ملف الشهادة المحدد. غير مُنفَّذ. |
| virtual [Import](./import/)(const ByteArrayPtr\&, const SecureStringPtr\&, X509KeyStorageFlags) | يستورد المعلومات من بيانات الشهادة المحددة. غير مُنفَّذ. |
| virtual [Import](./import/)(const ByteArrayPtr\&, const String\&, X509KeyStorageFlags) | يستورد المعلومات من بيانات الشهادة المحددة. غير مُنفَّذ. |
| virtual [Import](./import/)(const String\&) | يستورد المعلومات من ملف الشهادة المحدد. غير مُنفَّذ. |
| virtual [Import](./import/)(const ByteArrayPtr\&) | يستورد المعلومات من بيانات الشهادة المحددة. غير مُنفَّذ. |
| [operator=](./operator=/)(const X509Certificate\&) |  |
| virtual [Reset](./reset/)() | يعيد ضبط حالة الشهادة. |
| virtual [ToString](./tostring/)(bool) const | يعيد معلومات الشهادة بصيغة نصية. |
| [ToString](./tostring/)() const override | يعيد معلومات الشهادة بصيغة نصية. |
| [X509Certificate](./x509certificate/)(const X509Certificate\&) |  |
| [X509Certificate](./x509certificate/)() | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const String\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const SharedPtr\<X509Certificate\>\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&, const String\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&, const SecureStringPtr\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const String\&, const String\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const String\&, const SecureStringPtr\&) | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&, const String\&, X509KeyStorageFlags) | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&, const SecureStringPtr\&, X509KeyStorageFlags) | منشئ. |
| [X509Certificate](./x509certificate/)(const String\&, const String\&, X509KeyStorageFlags) | منشئ. |
| [X509Certificate](./x509certificate/)(const String\&, const SecureStringPtr\&, X509KeyStorageFlags) | منشئ. |
| [X509Certificate](./x509certificate/)(const ByteArrayPtr\&, const ByteArrayPtr\&, X509KeyStorageFlags) | منشئ. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | نوع المؤشر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Security::Cryptography::X509Certificates](../)
* Library [Aspose.Font for C++](../../)
