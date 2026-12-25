---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature طريقة"
linktitle: "VerifySignature"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature طريقة. يتحقق من توقيع DSA للهاش المحدد في C++."
type: docs
weight: 400
url: /ar/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


يتحقق من توقيع [DSA](../../dsa/) للهاش المحدد.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | تجزئة البيانات الموقعة. |
| rgbSignature | ArrayPtr\<uint8_t\> | التوقيع للتحقق منه. |

### ReturnValue

صحيح إذا كان التوقيع صالحًا، خطأ خلاف ذلك.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
