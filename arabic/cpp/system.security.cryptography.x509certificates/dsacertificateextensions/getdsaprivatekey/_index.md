---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey طريقة"
linktitle: "GetDSAPrivateKey"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey طريقة. يحصل على المفتاح الخاص DSA من الشهادة في C++."
type: docs
weight: 100
url: /ar/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsaprivatekey/
---
## DSACertificateExtensions::GetDSAPrivateKey method


يحصل على المفتاح الخاص [DSA](../../../system.security.cryptography/dsa/) من الشهادة.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| شهادة | const SharedPtr\<X509Certificate2\>\& | الشهادة. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) private key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) private key.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
