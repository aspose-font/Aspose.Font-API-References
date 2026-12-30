---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey método"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey método. Obtiene la clave privada RSA del certificado en C++."
type: docs
weight: 100
url: /es/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Obtiene la clave privada [RSA](../../../system.security.cryptography/rsa/) del certificado.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | const SharedPtr\<X509Certificate2\>\& | El certificado. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
