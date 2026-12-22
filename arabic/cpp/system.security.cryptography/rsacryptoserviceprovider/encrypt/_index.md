---
title: "System::Security::Cryptography::RSACryptoServiceProvider::Encrypt طريقة"
linktitle: "تشفير"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::RSACryptoServiceProvider::Encrypt طريقة. يشفر البيانات المدخلة باستخدام وضع الحشو المحدد في C++."
type: docs
weight: 400
url: /ar/cpp/system.security.cryptography/rsacryptoserviceprovider/encrypt/
---
## RSACryptoServiceProvider::Encrypt(ByteArrayPtr, SharedPtr\<RSAEncryptionPadding\>) method


تشفير البيانات المدخلة باستخدام وضع الحشو المحدد.

```cpp
ByteArrayPtr System::Security::Cryptography::RSACryptoServiceProvider::Encrypt(ByteArrayPtr data, SharedPtr<RSAEncryptionPadding> padding) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| data | ByteArrayPtr | مصفوفة [Byte](../../../system/byte/) للتشفير. |
| حشو | SharedPtr\<RSAEncryptionPadding\> | وضع الحشو. |

### ReturnValue

البيانات المشفرة في صيغة مصفوفة بايت.

## انظر أيضًا

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSAEncryptionPadding](../../rsaencryptionpadding/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
## RSACryptoServiceProvider::Encrypt(const ByteArrayPtr\&, bool) method


يشفر الرسالة. غير مُطبق.

```cpp
ByteArrayPtr System::Security::Cryptography::RSACryptoServiceProvider::Encrypt(const ByteArrayPtr &rgb, bool use_oaep)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| rgb | const ByteArrayPtr\& | [Data](../../../system.data/) للتشفير. |
| use_oaep | bool | صحيح لاستخدام حشو OAEP، خطأ لاستخدام حشو PKCS#1 v1.5. |

### ReturnValue

مصفوفة البيانات المشفرة.

## انظر أيضًا

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
