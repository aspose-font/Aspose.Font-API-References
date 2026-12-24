---
title: "System::Net::Security::EncryptionPolicy Enum"
linktitle: "EncryptionPolicy"
second_title: "Aspose.Font für C++"
description: "System::Net::Security::EncryptionPolicy Enum. Enumeriert die Verschlüsselungsrichtlinien in C++."
type: docs
weight: 400
url: /de/cpp/system.net.security/encryptionpolicy/
---
## EncryptionPolicy enum


Enumeriert die Verschlüsselungsrichtlinien.

```cpp
enum class EncryptionPolicy
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| RequireEncryption | 0 | Verschlüsselung erforderlich und niemals einen 'Null'-Cipher zulassen. |
| AllowNoEncryption | 1 | Vollverschlüsselung bevorzugen, aber ein 'Null'-Cipher kann verwendet werden, wenn der Server zustimmt. |
| NoEncryption | 2 | Keine Verschlüsselung zulassen und anfordern, dass ein 'Null'-Cipher verwendet wird, wenn das andere Endpunkt einen 'Null'-Cipher verarbeiten kann. |

## Siehe auch

* Namespace [System::Net::Security](../)
* Library [Aspose.Font for C++](../../)
