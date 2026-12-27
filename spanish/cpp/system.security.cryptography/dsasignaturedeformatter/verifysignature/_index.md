---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature método"
linktitle: "VerifySignature"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature método. Verifica la firma DSA del hash especificado en C++."
type: docs
weight: 400
url: /es/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Verifica la firma [DSA](../../dsa/) del hash especificado.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | Hash de los datos firmados. |
| rgbSignature | ArrayPtr\<uint8_t\> | Firma para verificar. |

### ReturnValue

True si la firma es válida, false en caso contrario.

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
