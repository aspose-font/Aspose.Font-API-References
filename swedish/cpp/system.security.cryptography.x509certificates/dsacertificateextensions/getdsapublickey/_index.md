---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metod"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metod. Hämtar DSA:s publika nyckel från certifikatet i C++."
type: docs
weight: 200
url: /sv/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


Hämtar [DSA](../../../system.security.cryptography/dsa/) publik nyckel från certifikatet.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| certifikat | const SharedPtr\<X509Certificate2\>\& | Certifikatet. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
