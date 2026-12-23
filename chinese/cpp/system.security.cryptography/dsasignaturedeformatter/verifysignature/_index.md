---
title: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature 方法"
linktitle: "VerifySignature"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::DSASignatureDeformatter::VerifySignature 方法。验证指定哈希的 DSA 签名（C++）。"
type: docs
weight: 400
url: /zh/cpp/system.security.cryptography/dsasignaturedeformatter/verifysignature/
---
## DSASignatureDeformatter::VerifySignature method


验证 [DSA](../../dsa/) 的指定哈希签名。

```cpp
bool System::Security::Cryptography::DSASignatureDeformatter::VerifySignature(ArrayPtr<uint8_t> rgbHash, ArrayPtr<uint8_t> rgbSignature) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rgbHash | ArrayPtr\<uint8_t\> | 已签名数据的哈希。 |
| rgbSignature | ArrayPtr\<uint8_t\> | 要验证的签名。 |

### ReturnValue

如果签名有效则为 True，否则为 false。

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
