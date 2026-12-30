---
title: "Enumeración System::Security::Permissions::SecurityPermissionFlag"
linktitle: "SecurityPermissionFlag"
second_title: "Aspose.Font para C++"
description: "Enumeración System::Security::Permissions::SecurityPermissionFlag. Indicadores del permiso de seguridad en C++."
type: docs
weight: 300
url: /es/cpp/system.security.permissions/securitypermissionflag/
---
## SecurityPermissionFlag enum


Indicadores del permiso de seguridad.

```cpp
enum class SecurityPermissionFlag
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| NoFlags | 0 | Sin acceso. |
| Aserción | 1 | Asegúrese de que se conceda el permiso. |
| UnmanagedCode | 2 | Llame al código no administrado. |
| SkipVerification | 4 | Omita la verificación del código. |
| Ejecución | 8 | Ejecute el código. |
| ControlThread | 16 | Realice operaciones en hilos. |
| ControlEvidence | 32 | Controle o modifique la evidencia de CLR. |
| ControlPolicy | 64 | Vea y cambie la política. |
| SerializationFormatter | 128 | Serializar. |
| ControlDomainPolicy | 256 | Establezca la política de dominio. |
| ControlPrincipal | 512 | Controle el objeto principal. |
| ControlAppDomain | 1024 | Controle el dominio de aplicación. |
| RemotingConfiguration | 2048 | Configure la comunicación remota. |
| Infraestructura | 4096 | Conéctese a la infraestructura de CLR. |
| BindingRedirects | 8192 | Realizar redirección explícita de enlace. |
| AllFlags | 16383 | Sin restricciones. |

## Ver también

* Namespace [System::Security::Permissions](../)
* Library [Aspose.Font for C++](../../)
