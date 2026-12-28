---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey yöntemi"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey yöntemi. C++'ta sertifikadan RSA genel anahtarını alır."
type: docs
weight: 200
url: /tr/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Sertifikadan [RSA](../../../system.security.cryptography/rsa/) genel anahtarını alır.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
