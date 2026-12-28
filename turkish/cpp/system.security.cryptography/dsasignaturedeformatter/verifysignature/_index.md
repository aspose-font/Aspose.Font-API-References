---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature metodu"
linktitle: "VerifySignature"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature metodu. Belirtilen hash'in DSA imzasını C++'ta doğrular."
type: docs
weight: 400
url: /tr/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Belirtilen hash'in [DSA](../../dsa/) imzasını doğrular.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | İmzalanmış verinin hash'i. |
| rgbSignature | ArrayPtr\<uint8_t\> | Doğrulanacak imza. |

### ReturnValue

İmza geçerliyse true, aksi takdirde false.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
