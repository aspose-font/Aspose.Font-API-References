---
title: "Méthode System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey. Obtient la clé publique RSA du certificat en C++."
type: docs
weight: 200
url: /fr/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Obtient la clé publique [RSA](../../../system.security.cryptography/rsa/) du certificat.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| certificat | const SharedPtr\<X509Certificate2\>\& | Le certificat. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
