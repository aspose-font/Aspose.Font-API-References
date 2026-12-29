---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey метод"
linktitle: "GetRSAPrivateKey"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey метод. Получает закрытый ключ RSA из сертификата в C++."
type: docs
weight: 100
url: /ru/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsaprivatekey/
---
## RSACertificateExtensions::GetRSAPrivateKey method


Получает [RSA](../../../system.security.cryptography/rsa/) закрытый ключ из сертификата.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | const SharedPtr\<X509Certificate2\>\& | Сертификат. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) private key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) private key.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
