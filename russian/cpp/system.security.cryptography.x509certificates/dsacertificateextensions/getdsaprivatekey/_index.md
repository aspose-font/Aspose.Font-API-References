---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey метод"
linktitle: "GetDSAPrivateKey"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey метод. Получает закрытый ключ DSA из сертификата в C++."
type: docs
weight: 100
url: /ru/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsaprivatekey/
---
## DSACertificateExtensions::GetDSAPrivateKey method


Получает закрытый ключ [DSA](../../../system.security.cryptography/dsa/) из сертификата.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | const SharedPtr\<X509Certificate2\>\& | Сертификат. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) private key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) private key.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
