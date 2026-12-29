---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey metod"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey metod. Hämtar RSA:s privata nyckel från certifikatet i C++."
type: docs
weight: 100
url: /sv/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Hämtar [RSA](../../../system.security.cryptography/rsa/) privat nyckel från certifikatet.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| certifikat | const SharedPtr\<X509Certificate2\>\& | Certifikatet. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
