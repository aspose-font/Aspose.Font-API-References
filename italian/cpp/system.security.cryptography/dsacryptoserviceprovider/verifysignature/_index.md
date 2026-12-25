---
title: "Metodo System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature"
linktitle: "VerifySignature"
second_title: "Aspose.Font per C++"
description: "Metodo System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature. Verifica la firma DSA per i dati specificati in C++."
type: docs
weight: 1900
url: /it/cpp/system.security.cryptography/dsacryptoserviceprovider/verifysignature/
---
## DSACryptoServiceProvider::VerifySignature method


Verifica la firma [DSA](../../dsa/) per i dati specificati.

```cpp
bool System::Security::Cryptography::DSACryptoServiceProvider::VerifySignature(ByteArrayPtr rgb_hash, ByteArrayPtr rgb_signature) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rgb_hash | ByteArrayPtr | [Data](../../../system.data/) firmati con **rgb_signature**. |
| rgb_signature | ByteArrayPtr | Firma [DSA](../../dsa/). |

### ReturnValue

true - se **rgb_signature** corrisponde alla firma [DSA](../../dsa/) calcolata su **rgb_hash**, altrimenti - false.

## Vedi anche

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Class [DSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
