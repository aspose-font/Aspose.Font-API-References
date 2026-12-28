---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey method"
linktitle: "GetECDsaPrivateKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey yöntemi. Sertifikadan C++'ta ECDsa özel anahtarını alır."
type: docs
weight: 100
url: /tr/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsaprivatekey/
---
## ECDsaCertificateExtensions::GetECDsaPrivateKey method


Sertifikadan [ECDsa](../../../system.security.cryptography/ecdsa/) özel anahtarını alır.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) private key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) private key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
