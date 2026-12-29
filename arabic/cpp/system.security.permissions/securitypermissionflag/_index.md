---
title: "تعداد System::Security::Permissions::SecurityPermissionFlag"
linktitle: "SecurityPermissionFlag"
second_title: "Aspose.Font لـ C++"
description: "تعداد System::Security::Permissions::SecurityPermissionFlag. علامات إذن الأمان في C++."
type: docs
weight: 300
url: /ar/cpp/system.security.permissions/securitypermissionflag/
---
## SecurityPermissionFlag enum


علامات إذن الأمان.

```cpp
enum class SecurityPermissionFlag
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| NoFlags | 0 | بدون وصول. |
| تأكيد | 1 | تأكد من أن الإذن مُعطى. |
| UnmanagedCode | 2 | استدعِ الكود غير المُدار. |
| SkipVerification | 4 | تخطي التحقق من الكود. |
| التنفيذ | 8 | نفّذ الكود. |
| ControlThread | 16 | قم بتنفيذ عمليات على الخيوط. |
| ControlEvidence | 32 | تحكم أو عدّل دليل CLR. |
| ControlPolicy | 64 | اعرض وغيّر السياسة. |
| SerializationFormatter | 128 | تسلسل. |
| ControlDomainPolicy | 256 | عيّن سياسة النطاق. |
| ControlPrincipal | 512 | تحكم في كائن principal. |
| ControlAppDomain | 1024 | تحكم في نطاق التطبيق. |
| RemotingConfiguration | 2048 | قم بتكوين الإرسال عن بُعد. |
| البنية التحتية. | 4096 | اتصل ببنية CLR التحتية. |
| BindingRedirects | 8192 | قم بتنفيذ إعادة توجيه ربط صريحة. |
| AllFlags | 16383 | غير مقيد. |

## انظر أيضًا

* Namespace [System::Security::Permissions](../)
* Library [Aspose.Font for C++](../../)
