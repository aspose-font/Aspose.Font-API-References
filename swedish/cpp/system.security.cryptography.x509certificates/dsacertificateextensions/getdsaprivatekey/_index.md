---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey metod"
linktitle: "GetDSAPrivateKey"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey metod. Hämtar DSA:s privata nyckel från certifikatet i C++."
type: docs
weight: 100
url: /sv/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsaprivatekey/
---
## DSACertificateExtensions::GetDSAPrivateKey method


Hämtar [DSA](../../../system.security.cryptography/dsa/) privat nyckel från certifikatet.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| certifikat | const SharedPtr\<X509Certificate2\>\& | Certifikatet. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) private key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) private key.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
