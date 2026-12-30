---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey método"
linktitle: "GetECDsaPublicKey"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey método. Obtiene la clave pública ECDsa del certificado en C++."
type: docs
weight: 200
url: /es/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsapublickey/
---
## ECDsaCertificateExtensions::GetECDsaPublicKey method


Obtiene la clave pública [ECDsa](../../../system.security.cryptography/ecdsa/) del certificado.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | const SharedPtr\<X509Certificate2\>\& | El certificado. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) public key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) public key.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
