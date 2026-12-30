---
title: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey method"
linktitle: "GetECDsaPrivateKey"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey method. يحصل على المفتاح الخاص بـ ECDsa من الشهادة في C++."
type: docs
weight: 100
url: /ar/cpp/system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsaprivatekey/
---
## ECDsaCertificateExtensions::GetECDsaPrivateKey method


يحصل على المفتاح الخاص بـ [ECDsa](../../../system.security.cryptography/ecdsa/) من الشهادة.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| شهادة | const SharedPtr\<X509Certificate2\>\& | الشهادة. |

### ReturnValue

[ECDsa](../../../system.security.cryptography/ecdsa/) private key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) private key.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
