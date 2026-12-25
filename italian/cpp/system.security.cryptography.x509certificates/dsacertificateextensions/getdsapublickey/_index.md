---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metodo"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey metodo. Ottiene la chiave pubblica DSA dal certificato in C++."
type: docs
weight: 200
url: /it/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


Ottiene la chiave pubblica [DSA](../../../system.security.cryptography/dsa/) dal certificato.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| certificato | const SharedPtr\<X509Certificate2\>\& | Il certificato. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
