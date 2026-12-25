---
title: "Metodo System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font per C++"
description: "Metodo System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey. Ottiene la chiave privata RSA dal certificato in C++."
type: docs
weight: 100
url: /it/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Ottiene la chiave privata [RSA](../../../system.security.cryptography/rsa/) dal certificato.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| certificato | const SharedPtr\<X509Certificate2\>\& | Il certificato. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
