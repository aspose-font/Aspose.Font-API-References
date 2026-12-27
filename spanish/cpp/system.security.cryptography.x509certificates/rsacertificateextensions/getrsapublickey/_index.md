---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey método"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey método. Obtiene la clave pública RSA del certificado en C++."
type: docs
weight: 200
url: /es/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Obtiene la clave pública [RSA](../../../system.security.cryptography/rsa/) del certificado.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | const SharedPtr\<X509Certificate2\>\& | El certificado. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
