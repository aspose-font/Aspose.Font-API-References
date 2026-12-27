---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey método"
linktitle: "GetECDsaPrivateKey"
second_title: "Aspose.Font para C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey método. Obtiene la clave privada ECDsa del certificado en C++."
type: docs
weight: 100
url: /es/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsaprivatekey/
---
## ECDsaCertificateExtensions::GetECDsaPrivateKey method


Obtiene la clave privada [ECDsa](../../../system.security.cryptography/ecdsa/) del certificado.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | const SharedPtr\<X509Certificate2\>\& | El certificado. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) private key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) private key.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
