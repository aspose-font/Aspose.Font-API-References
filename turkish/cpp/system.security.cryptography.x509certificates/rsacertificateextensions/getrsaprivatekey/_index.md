---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey yöntemi"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey yöntemi. C++'ta sertifikadan RSA özel anahtarını alır."
type: docs
weight: 100
url: /tr/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Sertifikadan [RSA](../../../system.security.cryptography/rsa/) özel anahtarını alır.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
