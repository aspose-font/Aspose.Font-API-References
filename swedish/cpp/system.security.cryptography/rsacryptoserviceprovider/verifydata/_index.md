---
title: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData metod"
linktitle: "VerifyData"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData metod. Kontrollerar datasignaturen i C++."
type: docs
weight: 1800
url: /sv/cpp/system.security.cryptography/rsacryptoserviceprovider/verifydata/
---
## RSACryptoServiceProvider::VerifyData method


Kontrollerar datasignatur.

```cpp
bool System::Security::Cryptography::RSACryptoServiceProvider::VerifyData(const ByteArrayPtr &buffer, const SharedPtr<Object> &halg, const ByteArrayPtr &signature)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| buffer | const ByteArrayPtr\& | [Data](../../../system.data/) att kontrollera signatur för. |
| halg | const SharedPtr\<Object\>\& | Hash-algoritm att använda. |
| signatur | const ByteArrayPtr\& | Signatur som mottagen. |

### ReturnValue

Sant om signaturen är giltig, falskt annars.

## Se även

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
