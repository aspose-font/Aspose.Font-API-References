---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey method"
linktitle: "GetECDsaPublicKey"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey method. Получает открытый ключ ECDsa из сертификата в C++."
type: docs
weight: 200
url: /ru/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsapublickey/
---
## ECDsaCertificateExtensions::GetECDsaPublicKey method


Получает открытый ключ [ECDsa](../../../system.security.cryptography/ecdsa/) из сертификата.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | const SharedPtr\<X509Certificate2\>\& | Сертификат. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) public key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) public key.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
