---
title: "Metodo System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font per C++"
description: "Metodo System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey. Ottiene la chiave pubblica RSA dal certificato in C++."
type: docs
weight: 200
url: /it/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Ottiene la chiave pubblica [RSA](../../../system.security.cryptography/rsa/) dal certificato.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| certificato | const SharedPtr\<X509Certificate2\>\& | Il certificato. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
