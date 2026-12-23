---
title: "System::Net::Security::LocalCertificateSelectionCallback 类型定义"
linktitle: "LocalCertificateSelectionCallback"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Security::LocalCertificateSelectionCallback 类型定义。用于在 C++ 中选择本地 SSL 证书的用户委托。"
type: docs
weight: 600
url: /zh/cpp/system.net.security/localcertificateselectioncallback/
---
## LocalCertificateSelectionCallback typedef


用于选择本地 SSL 证书的用户委托。

```cpp
using System::Net::Security::LocalCertificateSelectionCallback = 
System::MulticastDelegate<System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate>(
    System::SharedPtr<Object>, String,
    System::SharedPtr<System::Security::Cryptography::X509Certificates::X509CertificateCollection>,
    System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate>,
    System::ArrayPtr<String>)>
```

## 另请参阅

* Namespace [System::Net::Security](../)
* Library [Aspose.Font for C++](../../)
