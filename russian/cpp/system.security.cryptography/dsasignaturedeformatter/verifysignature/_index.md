---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature метод"
linktitle: "VerifySignature"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature метод. Проверяет DSA‑подпись указанного хеша в C++."
type: docs
weight: 400
url: /ru/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Проверяет [DSA](../../dsa/) подпись указанного хеша.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | Хеш подписанных данных. |
| rgbSignature | ArrayPtr\<uint8_t\> | Подпись для проверки. |

### ReturnValue

True, если подпись действительна, иначе false.

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
