---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature Methode"
linktitle: "VerifySignature"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature Methode. Verifiziert die DSA-Signatur des angegebenen Hashwerts in C++."
type: docs
weight: 400
url: /de/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Verifiziert die [DSA](../../dsa/) Signatur des angegebenen Hashwerts.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | Hashwert der signierten Daten. |
| rgbSignature | ArrayPtr\<uint8_t\> | Zu verifizierende Signatur. |

### ReturnValue

True, wenn die Signatur gültig ist, sonst false.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
