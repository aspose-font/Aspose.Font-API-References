---
title: "System::Net::Security::SslStream::Seek طريقة"
linktitle: "Seek"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Security::SslStream::Seek طريقة. يضبط موضع الـ stream الممثل بواسطة الكائن الحالي في C++."
type: docs
weight: 3300
url: /ar/cpp/system.net.security/sslstream/seek/
---
## SslStream::Seek method


يضبط موضع التدفق الممثل بالكائن الحالي.

```cpp
int64_t System::Net::Security::SslStream::Seek(int64_t offset, IO::SeekOrigin origin) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإزاحة | int64_t | الإزاحة بالبايت نسبةً إلى موضع محدد بواسطة **origin** |
| origin | IO::SeekOrigin | يحدد الموضع الذي يُحسب منه الإزاحة والاتجاه الذي تُحسب نحوه الإزاحة |

### ReturnValue

الموضع الجديد للدفق

## انظر أيضًا

* Enum [SeekOrigin](../../../system.io/seekorigin/)
* Class [SslStream](../)
* Namespace [System::Net::Security](../../)
* Library [Aspose.Font for C++](../../../)
