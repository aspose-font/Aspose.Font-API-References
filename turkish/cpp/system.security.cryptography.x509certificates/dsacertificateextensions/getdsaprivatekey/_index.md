---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey metodu"
linktitle: "GetDSAPrivateKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey metodu. C++'da sertifikadan DSA özel anahtarını alır."
type: docs
weight: 100
url: /tr/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsaprivatekey/
---
## DSACertificateExtensions::GetDSAPrivateKey method


Sertifikadan [DSA](../../../system.security.cryptography/dsa/) özel anahtarını alır.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) private key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) private key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
