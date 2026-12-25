---
title: "Metodo VerifySignature di System::Security::Cryptography::DSASignatureDeformatter"
linktitle: "VerifySignature"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature method. Verifica la firma DSA dell'hash specificato in C++."
type: docs
weight: 400
url: /it/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Verifica la firma [DSA](../../dsa/) dell'hash specificato.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | Hash dei dati firmati. |
| rgbSignature | ArrayPtr\<uint8_t\> | Firma da verificare. |

### ReturnValue

True se la firma è valida, false altrimenti.

## Vedi anche

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
