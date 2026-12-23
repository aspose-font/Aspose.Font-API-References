---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey 方法"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey 方法。获取证书中的 RSA 私钥（C++）。"
type: docs
weight: 100
url: /zh/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


从证书获取 [RSA](../../../system.security.cryptography/rsa/) 私钥。

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | const SharedPtr\<X509Certificate2\>\& | 该证书。 |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
