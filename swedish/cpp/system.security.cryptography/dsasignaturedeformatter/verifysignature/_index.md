---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature metod"
linktitle: "VerifySignature"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature metod. Verifierar DSA-signaturen för den angivna hashvärdet i C++."
type: docs
weight: 400
url: /sv/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


Verifierar [DSA](../../dsa/) signaturen för den angivna hashen.

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | Hashvärde för den signerade datan. |
| rgbSignature | ArrayPtr\<uint8_t\> | Signatur att verifiera. |

### ReturnValue

Sant om signaturen är giltig, annars falskt.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
