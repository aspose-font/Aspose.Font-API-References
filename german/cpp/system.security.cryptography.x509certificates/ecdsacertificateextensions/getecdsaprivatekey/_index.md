---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey Methode"
linktitle: "GetECDsaPrivateKey"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey Methode. Ruft den privaten ECDsa-Schlüssel aus dem Zertifikat in C++ ab."
type: docs
weight: 100
url: /de/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsaprivatekey/
---
## ECDsaCertificateExtensions::GetECDsaPrivateKey method


Ruft den privaten [ECDsa](../../../system.security.cryptography/ecdsa/) Schlüssel aus dem Zertifikat ab.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zertifikat | const SharedPtr\<X509Certificate2\>\& | Das Zertifikat. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) private key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) private key.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
