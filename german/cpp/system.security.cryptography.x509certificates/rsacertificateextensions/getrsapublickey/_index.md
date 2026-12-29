---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey Methode"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey-Methode. Gibt den RSA-Public-Key aus dem Zertifikat in C++ zurück."
type: docs
weight: 200
url: /de/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Liest den [RSA](../../../system.security.cryptography/rsa/) Public-Key aus dem Zertifikat.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zertifikat | const SharedPtr\<X509Certificate2\>\& | Das Zertifikat. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
