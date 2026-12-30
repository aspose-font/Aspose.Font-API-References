---
title: "Méthode System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey. Obtient la clé privée RSA du certificat en C++."
type: docs
weight: 100
url: /fr/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Obtient la clé privée [RSA](../../../system.security.cryptography/rsa/) du certificat.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| certificat | const SharedPtr\<X509Certificate2\>\& | Le certificat. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
