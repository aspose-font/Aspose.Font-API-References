---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey método"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey método. Obtiene la clave pública DSA del certificado en C++."
type: docs
weight: 200
url: /es/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


Obtiene la clave pública [DSA](../../../system.security.cryptography/dsa/) del certificado.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | const SharedPtr\<X509Certificate2\>\& | El certificado. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
