---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey-Methode"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey-Methode. Ruft den DSA-öffentlichen Schlüssel aus dem Zertifikat in C++ ab."
type: docs
weight: 200
url: /de/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


Liest den [DSA](../../../system.security.cryptography/dsa/) öffentlichen Schlüssel aus dem Zertifikat.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zertifikat | const SharedPtr\<X509Certificate2\>\& | Das Zertifikat. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
