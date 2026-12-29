---
title: "فئة System::Security::Permissions::SecurityPermission"
linktitle: "SecurityPermission"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Security::Permissions::SecurityPermission. فئة تصف إذن الأمان. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 100
url: /ar/cpp/system.security.permissions/securitypermission/
---
## SecurityPermission class


فئة تصف إذن الأمان. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class SecurityPermission : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Flags](./get_flags/)() | معلومات RTTI. |
| [IsUnrestricted](./isunrestricted/)() | يتحقق مما إذا كان الإذن غير مقيد. |
| [SecurityPermission](./securitypermission/)(PermissionState) | منشئ. |
| [SecurityPermission](./securitypermission/)(SecurityPermissionFlag) | منشئ. |
| [set_Flags](./set_flags/)(SecurityPermissionFlag) | يضبط العلامات المرتبطة بالإذن. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Security::Permissions](../)
* Library [Aspose.Font for C++](../../)
