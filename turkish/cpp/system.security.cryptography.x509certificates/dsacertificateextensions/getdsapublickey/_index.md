---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metodu"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metodu. C++'da sertifikadan DSA açık anahtarını alır."
type: docs
weight: 200
url: /tr/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


Sertifikadan [DSA](../../../system.security.cryptography/dsa/) açık anahtarını alır.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
