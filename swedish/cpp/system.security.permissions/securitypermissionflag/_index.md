---
title: "System::Security::Permissions::SecurityPermissionFlag enum"
linktitle: "SecurityPermissionFlag"
second_title: "Aspose.Font för C++"
description: "System::Security::Permissions::SecurityPermissionFlag enum. Flaggor för säkerhetsbehörighet i C++."
type: docs
weight: 300
url: /sv/cpp/system.security.permissions/securitypermissionflag/
---
## SecurityPermissionFlag enum


Flaggor för säkerhetsbehörigheten.

```cpp
enum class SecurityPermissionFlag
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| NoFlags | 0 | Ingen åtkomst. |
| Påstående | 1 | Påstå att behörigheten är beviljad. |
| UnmanagedCode | 2 | Anropa ohanterad kod. |
| SkipVerification | 4 | Hoppa över kodverifiering. |
| Exekvering | 8 | Exekvera kod. |
| ControlThread | 16 | Utför operationer på trådar. |
| ControlEvidence | 32 | Kontrollera eller ändra CLR-bevis. |
| ControlPolicy | 64 | Visa och ändra policy. |
| SerializationFormatter | 128 | Serialisera. |
| ControlDomainPolicy | 256 | Ställ in domänpolicy. |
| ControlPrincipal | 512 | Kontrollprincipal-objekt. |
| ControlAppDomain | 1024 | Kontrollera applikationsdomän. |
| RemotingConfiguration | 2048 | Konfigurera fjärranrop. |
| Infrastruktur | 4096 | Anslut till CLR-infrastruktur. |
| BindingRedirects | 8192 | Utför explicit bindningsomdirigering. |
| AllFlags | 16383 | Obegränsad. |

## Se även

* Namespace [System::Security::Permissions](../)
* Library [Aspose.Font for C++](../../)
