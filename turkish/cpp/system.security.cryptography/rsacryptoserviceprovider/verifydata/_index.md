---
title: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData method"
linktitle: "VerifyData"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData method. C++'ta veri imzasını kontrol eder."
type: docs
weight: 1800
url: /tr/cpp/system.security.cryptography/rsacryptoserviceprovider/verifydata/
---
## RSACryptoServiceProvider::VerifyData method


Veri imzasını kontrol eder.

```cpp
bool System::Security::Cryptography::RSACryptoServiceProvider::VerifyData(const ByteArrayPtr &buffer, const SharedPtr<Object> &halg, const ByteArrayPtr &signature)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| buffer | const ByteArrayPtr\& | [Data](../../../system.data/) imzayı kontrol etmek için. |
| halg | const SharedPtr\<Object\>\& | Kullanılacak hash algoritması. |
| imza | const ByteArrayPtr\& | Alındığı gibi imza. |

### ReturnValue

İmza geçerliyse doğru, aksi takdirde yanlış.

## Ayrıca Bakınız

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
