---
title: "نطاق System::Security::Cryptography::X509Certificates"
linktitle: "System::Security::Cryptography::X509Certificates"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام نطاق System::Security::Cryptography::X509Certificates في C++."
type: docs
weight: 6700
url: /ar/cpp/system.security.cryptography.x509certificates/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [DSACertificateExtensions](./dsacertificateextensions/) | يوفر طرقًا لاسترجاع مفاتيح [DSA](../system.security.cryptography/dsa/) من كائنات [X509Certificate2](./x509certificate2/). |
| [ECDsaCertificateExtensions](./ecdsacertificateextensions/) | يوفر طرقًا لاسترجاع مفاتيح [ECDsa](../system.security.cryptography/ecdsa/) من كائنات [X509Certificate2](./x509certificate2/). |
| [PublicKey](./publickey/) | يمثل معلومات المفتاح العام لشهادة X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [RSACertificateExtensions](./rsacertificateextensions/) | يوفر طرقًا لاسترجاع مفاتيح [RSA](../system.security.cryptography/rsa/) من كائنات [X509Certificate2](./x509certificate2/). |
| [X500DistinguishedName](./x500distinguishedname/) | يمثل الاسم المميز لشهادة X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509Certificate](./x509certificate/) | شهادة X.509 الإصدار 3. لا يتم دعم الشهادات المشفرة. يتم دعم علم [X509KeyStorageFlags::DefaultKeySet](./x509keystorageflags/) فقط. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509Certificate2](./x509certificate2/) | يمثل شهادة X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509Certificate2Collection](./x509certificate2collection/) | مجموعة من كائنات شهادة X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509Certificate2CollectionPtr](./x509certificate2collectionptr/) | مؤشر إلى مجموعة من شهادات X509. هذا النوع هو مؤشر لإدارة حذف الكائنات الأخرى. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [X509CertificateCollection](./x509certificatecollection/) | مجموعة من كائنات شهادة X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509CertificateCollectionPtr](./x509certificatecollectionptr/) | مؤشر إلى مجموعة من شهادات X509. هذا النوع هو مؤشر لإدارة حذف الكائنات الأخرى. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [X509Chain](./x509chain/) | يمثل سلسلة شهادات X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509ChainPolicy](./x509chainpolicy/) | سياسة السلسلة التي سيتم تطبيقها عند بناء سلسلة شهادات X509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509ChainStatus](./x509chainstatus/) | يخزن حالة سلسلة X509 ومعلومات الأخطاء. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509Extension](./x509extension/) | كائن امتداد للاحتفاظ بالمعلومات الإضافية المرتبطة بشهادة X.509. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509ExtensionCollection](./x509extensioncollection/) | مجموعة من كائنات الامتداد. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509ExtensionCollectionPtr](./x509extensioncollectionptr/) | مؤشر إلى مجموعة من امتدادات X509. هذا النوع هو مؤشر لإدارة حذف الكائنات الأخرى. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [X509ExtensionEnumerator](./x509extensionenumerator/) | عداد للتنقل عبر مجموعة الامتدادات. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [X509KeyUsageExtension](./x509keyusageextension/) | كائن الامتداد للاحتفاظ بمعلومات إضافية حول استخدام المفتاح. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/) . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
## Enums

| تعداد | الوصف |
| --- | --- |
| [X500DistinguishedNameFlags](./x500distinguishednameflags/) | قواعد تنسيق الاسم المميز لشهادة X509. |
| [X509ChainStatusFlags](./x509chainstatusflags/) |  |
| [X509ContentType](./x509contenttype/) | تنسيق شهادة X.509. |
| [X509IncludeOption](./x509includeoption/) | يحدد أي الشهادات في السلسلة يجب تضمينها. |
| [X509KeyStorageFlags](./x509keystorageflags/) | يحدد كيفية تخزين المفتاح. |
| [X509KeyUsageFlags](./x509keyusageflags/) | يحدد كيفية استخدام مفتاح الشهادة. |
| [X509NameType](./x509nametype/) | نوع الاسم المحتوى في شهادة X.509 والذي يتعلق إما بالمُصدر أو بالموضوع الخاص بالشهادة. |
| [X509RevocationFlag](./x509revocationflag/) |  |
| [X509VerificationFlags](./x509verificationflags/) |  |
