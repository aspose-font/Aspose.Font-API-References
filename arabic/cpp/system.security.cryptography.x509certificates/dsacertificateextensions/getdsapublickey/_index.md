---
title: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey طريقة"
linktitle: "GetDSAPublicKey"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey طريقة. يحصل على المفتاح العام DSA من الشهادة في C++."
type: docs
weight: 200
url: /ar/cpp/system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey method


يحصل على المفتاح العام [DSA](../../../system.security.cryptography/dsa/) من الشهادة.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| شهادة | const SharedPtr\<X509Certificate2\>\& | الشهادة. |

### ReturnValue

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Font for C++](../../../)
