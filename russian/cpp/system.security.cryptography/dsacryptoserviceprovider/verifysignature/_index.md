---
title: "Метод System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature"
linktitle: "VerifySignature"
second_title: "Aspose.Font для C++"
description: "Метод System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature. Проверяет DSA‑подпись для указанных данных в C++."
type: docs
weight: 1900
url: /ru/cpp/system.security.cryptography/dsacryptoserviceprovider/verifysignature/
---
## DSACryptoServiceProvider::VerifySignature method


Проверить [DSA](../../dsa/) подпись для указанных данных.

```cpp
bool System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature(ByteArrayPtr rgb_hash, ByteArrayPtr rgb_signature) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| rgb_hash | ByteArrayPtr | [Data](../../../system.data/) подписаны с помощью **rgb_signature**. |
| rgb_signature | ByteArrayPtr | [DSA](../../dsa/) подпись. |

### ReturnValue

true — если **rgb_signature** соответствует [DSA](../../dsa/) подписи, вычисленной на **rgb_hash**, иначе — false.

## См. также

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Class [DSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
