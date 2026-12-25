---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey Methode"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey Methode. Gibt den RSA-Privatschlüssel aus dem Zertifikat zurück, in C++."
type: docs
weight: 100
url: /de/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Gibt den [RSA](../../../system.security.cryptography/rsa/) Privatschlüssel aus dem Zertifikat zurück.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zertifikat | const SharedPtr\<X509Certificate2\>\& | Das Zertifikat. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
