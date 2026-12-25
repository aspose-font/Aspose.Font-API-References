---
title: "System::Net::Sockets::NetworkStream::Seek method"
linktitle: "Seek"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Sockets::NetworkStream::Seek method. يضبط موضع الدفق الممثل بالكيان الحالي في C++."
type: docs
weight: 2000
url: /ar/cpp/system.net.sockets/networkstream/seek/
---
## NetworkStream::Seek method


يضبط موضع التدفق الممثل بالكائن الحالي.

```cpp
int64_t System::Net::Sockets::NetworkStream::Seek(int64_t offset, IO::SeekOrigin origin) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإزاحة | int64_t | الإزاحة بالبايت نسبةً إلى موضع محدد بواسطة **origin** |
| origin | IO::SeekOrigin | يحدد الموضع الذي يُحسب منه الإزاحة والاتجاه الذي تُحسب نحوه الإزاحة |

### ReturnValue

الموضع الجديد للدفق

## انظر أيضًا

* Enum [SeekOrigin](../../../system.io/seekorigin/)
* Class [NetworkStream](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
