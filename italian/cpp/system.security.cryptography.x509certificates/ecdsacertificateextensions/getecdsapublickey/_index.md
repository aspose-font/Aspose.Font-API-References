---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey method"
linktitle: "GetECDsaPublicKey"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey method. Ottiene la chiave pubblica ECDsa dal certificato in C++."
type: docs
weight: 200
url: /it/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsapublickey/
---
## ECDsaCertificateExtensions::GetECDsaPublicKey method


Ottiene la chiave pubblica [ECDsa](../../../system.security.cryptography/ecdsa/) dal certificato.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| certificato | const SharedPtr\<X509Certificate2\>\& | Il certificato. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) public key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) public key.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
