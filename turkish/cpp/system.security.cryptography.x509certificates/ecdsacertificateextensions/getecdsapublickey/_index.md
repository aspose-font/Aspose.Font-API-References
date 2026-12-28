---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey method"
linktitle: "GetECDsaPublicKey"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey yöntemi. Sertifikadan C++'ta ECDsa genel anahtarını alır."
type: docs
weight: 200
url: /tr/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsapublickey/
---
## ECDsaCertificateExtensions::GetECDsaPublicKey method


Sertifikadan [ECDsa](../../../system.security.cryptography/ecdsa/) genel anahtarını alır.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | const SharedPtr\<X509Certificate2\>\& | Bu sertifika. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) public key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) public key.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
