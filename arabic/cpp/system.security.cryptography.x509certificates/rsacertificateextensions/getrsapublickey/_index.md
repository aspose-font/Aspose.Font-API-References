---
title: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey method"
linktitle: "GetRSAPublicKey"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey method. يحصل على المفتاح العام RSA من الشهادة في C++."
type: docs
weight: 200
url: /ar/cpp/system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey method


يحصل على المفتاح العام [RSA](../../../system.security.cryptography/rsa/) من الشهادة.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| شهادة | const SharedPtr\<X509Certificate2\>\& | الشهادة. |

### ReturnValue

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
