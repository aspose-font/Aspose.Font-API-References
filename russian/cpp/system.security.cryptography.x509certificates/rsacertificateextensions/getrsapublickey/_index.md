---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey метод"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey метод. Получает открытый ключ RSA из сертификата в C++."
type: docs
weight: 200
url: /ru/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


Получает [RSA](../../../system.security.cryptography/rsa/) открытый ключ из сертификата.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | const SharedPtr\<X509Certificate2\>\& | Сертификат. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
