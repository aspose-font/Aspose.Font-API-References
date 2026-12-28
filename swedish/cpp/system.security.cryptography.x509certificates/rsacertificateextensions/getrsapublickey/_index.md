---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey metod"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey metod. Hämtar RSA:s publika nyckel från certifikatet i C++."
type: docs
weight: 200
url: /sv/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Hämtar [RSA](../../../system.security.cryptography/rsa/) publik nyckel från certifikatet.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| certifikat | const SharedPtr\<X509Certificate2\>\& | Certifikatet. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
